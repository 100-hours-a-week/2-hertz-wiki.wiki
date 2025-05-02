<h1><strong>1. 배경</strong></h1>
<h3>1-1. 프로젝트 목표</h3>
<blockquote>
<p>자연스럽고 가벼운 소통을 이어가기 위한 비공식 대화 공간을 제공한다.</p>
</blockquote>
<h3>1-2. 문제 정의</h3>
<blockquote>
<p>조직 내 대화가 일회성에 그치는 문제를 해결하고, 연결이 지속될 수 있는 공간이 부족했다.</p>
</blockquote>
<hr>
<h1><strong>2. 설계 및 기술 자료</strong></h1>
<h2>2-1. ERD 설계서</h2>
<p><a href="https://www.erdcloud.com/d/FHYJSh9Ack7XRzqFi">ERD Cloud</a></p>

테이블명 | 설명
-- | --
signal_room | 시그널 룸 정보 테이블
signal_message | 시그널 룸 내 메세지 정보 테이블
channel_room | 그룹/개인 채널 목록 테이블
channel_join | 채널 참여 정보 테이블
channel_message | 채널 내 메세지 테이블
channel_message_last_read | 사용자별 채널 내 마지막으로 읽은 메세지


<ul>
<li>DDL 스크립트
<ul>
<li>
<p>signal_room</p>
<pre><code class="language-sql">CREATE TABLE signal_room (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '시그널 룸 아이디',
    sender_user_id BIGINT NOT NULL COMMENT '시그널을 보낸 사용자 아이디',
    receiver_user_id BIGINT NOT NULL COMMENT '시그널을 받은 사용자 아이디',
    category VARCHAR(10) NOT NULL COMMENT '카테고리 (ENUM: 친구, 커플, 반려구)',
    sender_matching_status VARCHAR(15) NOT NULL DEFAULT 'SIGNAL' COMMENT '보낸 사용자의 매칭 상태 (ENUM: 시그널, 매칭 성공, 매칭 실패)',
    receiver_matching_status VARCHAR(15) NOT NULL DEFAULT 'SIGNAL' COMMENT '받은 사용자의 매칭 상태 (ENUM: 시그널, 매칭 성공, 매칭 실패)',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성 일시',
    
    PRIMARY KEY (id),
    CONSTRAINT fk_signal_room_sender FOREIGN KEY (sender_user_id) REFERENCES user(id),
    CONSTRAINT fk_signal_room_receiver FOREIGN KEY (receiver_user_id) REFERENCES user(id)
);
</code></pre>
</li>
<li>
<p>signal_message</p>
<pre><code class="language-sql">CREATE TABLE signal_message (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '메시지 아이디',
    signal_room_id BIGINT NOT NULL COMMENT '시그널 룸 아이디',
    sender_user_id BIGINT NOT NULL COMMENT '메시지를 보낸 사용자 아이디',
    message VARCHAR(300) NOT NULL COMMENT '메시지 내용',
    is_read BOOLEAN NOT NULL DEFAULT FALSE COMMENT '메시지 읽음 여부',
    send_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '메시지 전송 일시',
    
    PRIMARY KEY (id),
    CONSTRAINT fk_signal_message_room FOREIGN KEY (signal_room_id) REFERENCES signal_room(id),
    CONSTRAINT fk_signal_message_sender FOREIGN KEY (sender_user_id) REFERENCES user(id)
);
</code></pre>
</li>
<li>
<p>channel_room</p>
<pre><code class="language-sql">CREATE TABLE channel_room (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '채널 아이디',
    category VARCHAR(10) NOT NULL COMMENT '카테고리 (ENUM: 밥친구, 커플, 스터디, 동아리, 반려구)',
    channel_name VARCHAR(20) NULL COMMENT '채널명 (그룹 채널만 입력, 개인 채널은 NULL)',
    channel_content VARCHAR(100) NULL COMMENT '채널 소개 (그룹 채널만 입력, 개인 채널은 NULL)',
    current_user INT NOT NULL COMMENT '현재 인원 수',
    max_user INT NOT NULL COMMENT '최대 인원 수 (그룹 채널만 3~10명 제한)',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '채널 생성 시각',
    modified_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '채널 수정 시각',
    deleted_at TIMESTAMP NULL COMMENT '채널 삭제 시각',
    
    PRIMARY KEY (id)
);
</code></pre>
</li>
<li>
<p>channel_join</p>
<pre><code class="language-sql">CREATE TABLE channel_join (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '참여 정보 아이디',
    channel_room_id BIGINT NOT NULL COMMENT '참여한 채널 아이디',
    user_id BIGINT NOT NULL COMMENT '참여한 사용자 아이디',
    
    PRIMARY KEY (id),
    CONSTRAINT fk_channel_join_room FOREIGN KEY (channel_room_id) REFERENCES channel_room(id),
    CONSTRAINT fk_channel_join_user FOREIGN KEY (user_id) REFERENCES user(id)
);
</code></pre>
</li>
<li>
<p>channel_message</p>
<pre><code class="language-sql">CREATE TABLE channel_message (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '채널 메시지 아이디',
    channel_room_id BIGINT NOT NULL COMMENT '채널 아이디',
    sender_user_id BIGINT NOT NULL COMMENT '메시지 보낸 사용자 아이디',
    message VARCHAR(300) NOT NULL COMMENT '메시지 내용',
    send_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '메시지 전송 시각',
    
    PRIMARY KEY (id),
    CONSTRAINT fk_channel_message_room FOREIGN KEY (channel_room_id) REFERENCES channel_room(id),
    CONSTRAINT fk_channel_message_sender FOREIGN KEY (sender_user_id) REFERENCES user(id)
);

</code></pre>
</li>
<li>
<p>channel_message_last_read</p>
<pre><code class="language-sql">CREATE TABLE channel_message_last_read (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '마지막 읽은 메시지 아이디',
    channel_id BIGINT NOT NULL COMMENT '채널 아이디',
    last_message_read_id BIGINT NOT NULL COMMENT '마지막으로 읽은 메시지 아이디',
    user_id BIGINT NOT NULL COMMENT '사용자 아이디',
    last_read_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '마지막 읽은 시각',
    
    PRIMARY KEY (id),
    CONSTRAINT fk_last_read_channel FOREIGN KEY (channel_id) REFERENCES channel_room(id),
    CONSTRAINT fk_last_read_user FOREIGN KEY (user_id) REFERENCES user(id),
    CONSTRAINT fk_last_read_message FOREIGN KEY (last_message_read_id) REFERENCES channel_message(id)
);

</code></pre>
</li>
</ul>
</li>
</ul>
<h2>2-2. API 명세서</h2>
<!-- notionvc: 0a7e87cf-1ee6-457f-a711-1d2611091354 --># **1. 배경**

### 1-1. 프로젝트 목표

> 자연스럽고 가벼운 소통을 이어가기 위한 비공식 대화 공간을 제공한다.
> 

### 1-2. 문제 정의

> 조직 내 대화가 일회성에 그치는 문제를 해결하고, 연결이 지속될 수 있는 공간이 부족했다.
> 

---

# **2. 설계 및 기술 자료**

## 2-1. ERD 설계서

[[Tuning](https://www.erdcloud.com/d/FHYJSh9Ack7XRzqFi)](https://www.erdcloud.com/d/FHYJSh9Ack7XRzqFi)

| **테이블명** | **설명** |
| --- | --- |
| signal_room | 시그널 룸 정보 테이블 |
| signal_message | 시그널 룸 내 메세지 정보 테이블 |
| channel_room | 그룹/개인 채널 목록 테이블 |
| channel_join | 채널 참여 정보 테이블 |
| channel_message | 채널 내 메세지 테이블 |
| channel_message_last_read | 사용자별 채널 내 마지막으로 읽은 메세지 |
- DDL 스크립트
    - signal_room
        
        ```sql
        CREATE TABLE signal_room (
            id BIGINT NOT NULL AUTO_INCREMENT COMMENT '시그널 룸 아이디',
            sender_user_id BIGINT NOT NULL COMMENT '시그널을 보낸 사용자 아이디',
            receiver_user_id BIGINT NOT NULL COMMENT '시그널을 받은 사용자 아이디',
            category VARCHAR(10) NOT NULL COMMENT '카테고리 (ENUM: 친구, 커플, 반려구)',
            sender_matching_status VARCHAR(15) NOT NULL DEFAULT 'SIGNAL' COMMENT '보낸 사용자의 매칭 상태 (ENUM: 시그널, 매칭 성공, 매칭 실패)',
            receiver_matching_status VARCHAR(15) NOT NULL DEFAULT 'SIGNAL' COMMENT '받은 사용자의 매칭 상태 (ENUM: 시그널, 매칭 성공, 매칭 실패)',
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '생성 일시',
            
            PRIMARY KEY (id),
            CONSTRAINT fk_signal_room_sender FOREIGN KEY (sender_user_id) REFERENCES user(id),
            CONSTRAINT fk_signal_room_receiver FOREIGN KEY (receiver_user_id) REFERENCES user(id)
        );
        ```
        
    - signal_message
        
        ```sql
        CREATE TABLE signal_message (
            id BIGINT NOT NULL AUTO_INCREMENT COMMENT '메시지 아이디',
            signal_room_id BIGINT NOT NULL COMMENT '시그널 룸 아이디',
            sender_user_id BIGINT NOT NULL COMMENT '메시지를 보낸 사용자 아이디',
            message VARCHAR(300) NOT NULL COMMENT '메시지 내용',
            is_read BOOLEAN NOT NULL DEFAULT FALSE COMMENT '메시지 읽음 여부',
            send_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '메시지 전송 일시',
            
            PRIMARY KEY (id),
            CONSTRAINT fk_signal_message_room FOREIGN KEY (signal_room_id) REFERENCES signal_room(id),
            CONSTRAINT fk_signal_message_sender FOREIGN KEY (sender_user_id) REFERENCES user(id)
        );
        ```
        
    - channel_room
        
        ```sql
        CREATE TABLE channel_room (
            id BIGINT NOT NULL AUTO_INCREMENT COMMENT '채널 아이디',
            category VARCHAR(10) NOT NULL COMMENT '카테고리 (ENUM: 밥친구, 커플, 스터디, 동아리, 반려구)',
            channel_name VARCHAR(20) NULL COMMENT '채널명 (그룹 채널만 입력, 개인 채널은 NULL)',
            channel_content VARCHAR(100) NULL COMMENT '채널 소개 (그룹 채널만 입력, 개인 채널은 NULL)',
            current_user INT NOT NULL COMMENT '현재 인원 수',
            max_user INT NOT NULL COMMENT '최대 인원 수 (그룹 채널만 3~10명 제한)',
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '채널 생성 시각',
            modified_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '채널 수정 시각',
            deleted_at TIMESTAMP NULL COMMENT '채널 삭제 시각',
            
            PRIMARY KEY (id)
        );
        ```
        
    - channel_join
        
        ```sql
        CREATE TABLE channel_join (
            id BIGINT NOT NULL AUTO_INCREMENT COMMENT '참여 정보 아이디',
            channel_room_id BIGINT NOT NULL COMMENT '참여한 채널 아이디',
            user_id BIGINT NOT NULL COMMENT '참여한 사용자 아이디',
            
            PRIMARY KEY (id),
            CONSTRAINT fk_channel_join_room FOREIGN KEY (channel_room_id) REFERENCES channel_room(id),
            CONSTRAINT fk_channel_join_user FOREIGN KEY (user_id) REFERENCES user(id)
        );
        ```
        
    - channel_message
        
        ```sql
        CREATE TABLE channel_message (
            id BIGINT NOT NULL AUTO_INCREMENT COMMENT '채널 메시지 아이디',
            channel_room_id BIGINT NOT NULL COMMENT '채널 아이디',
            sender_user_id BIGINT NOT NULL COMMENT '메시지 보낸 사용자 아이디',
            message VARCHAR(300) NOT NULL COMMENT '메시지 내용',
            send_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '메시지 전송 시각',
            
            PRIMARY KEY (id),
            CONSTRAINT fk_channel_message_room FOREIGN KEY (channel_room_id) REFERENCES channel_room(id),
            CONSTRAINT fk_channel_message_sender FOREIGN KEY (sender_user_id) REFERENCES user(id)
        );
        
        ```
        
    - channel_message_last_read
        
        ```sql
        CREATE TABLE channel_message_last_read (
            id BIGINT NOT NULL AUTO_INCREMENT COMMENT '마지막 읽은 메시지 아이디',
            channel_id BIGINT NOT NULL COMMENT '채널 아이디',
            last_message_read_id BIGINT NOT NULL COMMENT '마지막으로 읽은 메시지 아이디',
            user_id BIGINT NOT NULL COMMENT '사용자 아이디',
            last_read_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '마지막 읽은 시각',
            
            PRIMARY KEY (id),
            CONSTRAINT fk_last_read_channel FOREIGN KEY (channel_id) REFERENCES channel_room(id),
            CONSTRAINT fk_last_read_user FOREIGN KEY (user_id) REFERENCES user(id),
            CONSTRAINT fk_last_read_message FOREIGN KEY (last_message_read_id) REFERENCES channel_message(id)
        );
        
        ```
        

## 2-2. API 명세서