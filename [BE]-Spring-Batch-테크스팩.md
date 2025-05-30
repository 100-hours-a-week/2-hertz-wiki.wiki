<h2><strong>배경 (Background)</strong></h2>
<ul>
<li><strong>프로젝트 목표 (Objective):</strong> 조직 내 매칭 결과를 AI가 자동으로 작성한 ‘튜닝 리포트’ 형태의 뉴스 콘텐츠로 가공하고, 해당 결과를 사용자들에게 정기적 알림으로 전달함으로써 서비스의 재미와 몰입도를 극대화함</li>
<li><strong>문제 정의 (Problem):</strong>
<ul>
<li>튜닝 리포트 작성은 AI 서버와의 비동기 통신이 필요, 생성 타이밍을 통제하기 어려움</li>
<li>수동 트리거 혹은 사용자 요청 기반의 리포트 생성은 사용자 경험을 저해할 수 있음</li>
<li>매칭 결과에 대한 알림 전달이 누락되거나 타이밍이 어긋나는 경우, 서비스 신뢰도가 저하됨</li>
</ul>
</li>
<li><strong>가설 (Hypothesis):</strong>
<ul>
<li>Spring Batch를 이용해 매칭 상태가 확정된 사용자들에 한해서 알림이 가기 전날 새벽동안 튜닝 리포트를 생성하고, 사용자에게 알림을 발송 → 사용자 참여율과 리텐션이 높아질 수 있음</li>
</ul>
</li>
</ul>
<h3><strong>목표가 아닌 것 (Non-goals)</strong></h3>
<ul>
<li>실시간 리포트 생성: 본 시스템은 배치 기반이며, 실시간 생성은 별도 서비스로 관리함</li>
<li>개별 리포트 수정 기능: AI가 생성한 리포트는 수정 불가한 콘텐츠로 간주하며, 별도 편집 기능은 고려 대상이 아님</li>
</ul>
<p></p>
<h2><strong>설계 및 기술 문서 (Architecture &amp; Technical Docs)</strong></h2>
<h3><strong>튜닝 리포트</strong></h3>
<ul>
<li>
<p><strong>전체 프로세스 개요</strong></p>
<ol>
<li>AI 분석 결과 저장
<ol>
<li>AI 서버가 사용자 간 매칭 데이터를 분석하여 백엔드로 전송</li>
<li>백엔드는 해당 결과를 DB에 저장 (<code>tuning_report</code> 내 <code>is_visible = false</code> 초기값 저장)</li>
</ol>
</li>
<li>Spring Batch 실행 트리거 (카테고리 별 해당 요일의 오후 12:30마다)
<ol>
<li>일정 시간이 지난 튜닝 리포트 중 <code>is_visible = false</code> 인 항목 조회</li>
<li>해당 리포트의 <code>is_visble = true</code>로 상태 변경</li>
<li>사용자에게 알림 전송</li>
</ol>
</li>
</ol>
</li>
<li>
<p>Spring Batch 설계 구성</p>

구성<br>요소 | 이름 | 설명
-- | -- | --
**Job** | `TuningReportVisibilityUpdateJob` | 하나의 배치 작업 단위<br>이 Job은 일정 주기로 실행되며, 공개되지 않은 튜닝 리포트를 찾아서 공개 처리함 |
**Step** | `updateVisibilityStep` | Job 내부에서 실제 작업이 수행되는 단위 단계<br>한 Step은 Reader → Processor → Writer 순서로 구성됨 | 
**Reader** | `JpaPagingItemReader<TuningReport>`  또는 `JdbcPagingItemReader` | DB에서 아직 공개되지 않은 리포트를 일정 개수씩 조회함<br>조회 조건 : `is_visible = false` | 
**Writer** | `ItemWriter<TuningReport>`  또는 `JpaItemWriter` | 읽어온 리포트들의 `is_visible` 값을 `true`로 변경함<br>배치 작업 종료 후 알림 서비스를 호출해 사용자에게 리포트가 공개되었다는<br> 메시지를 보냄 | 

<ul>
<li>각 파일에 하나의 역할만 부여하여 단일 책임</li>
<li>추후 다른 형태의 튜닝 리포트 배치를 추가하더라도 Job, Step, Reader, Writer만 쉽게 생성 가능</li>
<li>각 컴포넌트에 대해 개별 단위 테스트 가능</li>
<li>특정 컴포넌트 예외 시 분리 대응이 쉬움</li>
</ul>
</li>
<li>
<p>예외 처리 전략</p>
<ul>
<li>
<p><strong>faultTolerant() + skip() / retry()</strong></p>
<ul>
<li>faultTolerant() : skip(), retry() 등을 활성화하는 선언</li>
<li>skip() : 특정 예외 발생 시 해당 아이템만 건너뛰고 계속 진행</li>
<li>retry() : 일시적인 예외는 몇 번 재시도 후 계속 진행</li>
</ul>
<pre><code class="language-java">.step(&quot;updateVisibilityStep&quot;)
    .&lt;TuningReport, TuningReport&gt;chunk(10)
    .reader(reader)
    .writer(writer)
    .faultTolerant()
    .skip(NotificationSendException.class)        // 알림 전송 실패는 그냥 skip
    .skipLimit(10)                                // 최대 10번까지만 skip 허용
    .retry(OptimisticLockingFailureException.class) // DB 충돌은 재시도
    .retryLimit(3)                                // 3번까지 retry
</code></pre>
</li>
<li>
`JobExecutionListener` 또는 `StepExecutionListener` 사용
<ul>
<li>전체 Job의 성공/실패 여부를 한 번에 볼 수 있음</li>
</ul>
<pre><code class="language-java">@Bean
public JobExecutionListener jobLoggerListener() {
    return new JobExecutionListener() {
        @Override
        public void afterJob(JobExecution jobExecution) {
            if (jobExecution.getStatus() == BatchStatus.COMPLETED) {
                log.info(&quot;✅ 튜닝 리포트 공개 작업 완료!&quot;);
            } else {
                log.error(&quot;❌ 튜닝 리포트 공개 작업 실패! 상태: {}&quot;, jobExecution.getStatus());
            }
        }
    };
}
</code></pre>
</li>

- 예외 종류
  - 알림 전송 실패 : `NotificationSendException` 후 `skip()`
  - DB 저장 중 충돌 : `OptimisticLockingFailureException` → `retry()`로 감싸기
  - Runtime Error : 로그 남기고 `skipLimit` 이내로 처리 (전체 Job이 멈추지 않도록 함)


</ul>
</li>
</ul>
<!-- notionvc: d153c5c8-f687-4ed7-b4de-6a90b1cacedf -->