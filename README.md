/*
  Project: Ultrasonic Countdown Security System
  Function: Blue LED (Idle) -> Detect -> Red LED -> Countdown -> Buzzer
*/

// 1. 핀 번호 설정
const int trigPin = 12;       // 초음파 발신
const int echoPin = 13;       // 초음파 수신
const int blueLed = A0;       // 파란색 LED (평상시)
const int redLed = A1;        // 빨간색 LED (감지시)
const int buzzer = A2;        // 부저 (소리 출력)

// 7세그먼트 핀 (a, b, c, d, e, f, g 순서)
// 핀 번호: 2, 3, 4, 5, 6, 7, 8 에 연결한다고 가정
int segmentPins[] = {2, 3, 4, 5, 6, 7, 8};

// 0~9까지의 숫자 패턴 (1은 켜짐, 0은 꺼짐 / 공통 음극 기준)
byte numbers[10][7] = {
  {1, 1, 1, 1, 1, 1, 0}, // 0
  {0, 1, 1, 0, 0, 0, 0}, // 1
  {1, 1, 0, 1, 1, 0, 1}, // 2
  {1, 1, 1, 1, 0, 0, 1}, // 3
  {0, 1, 1, 0, 0, 1, 1}, // 4
  {1, 0, 1, 1, 0, 1, 1}, // 5
  {1, 0, 1, 1, 1, 1, 1}, // 6
  {1, 1, 1, 0, 0, 0, 0}, // 7
  {1, 1, 1, 1, 1, 1, 1}, // 8
  {1, 1, 1, 1, 0, 1, 1}  // 9
};

// 감지 거리 기준 (cm)
const int detectRange = 50; 

void setup() {
  // 핀 모드 설정
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(blueLed, OUTPUT);
  pinMode(redLed, OUTPUT);
  pinMode(buzzer, OUTPUT);
  
  // 세그먼트 핀 출력 설정
  for(int i=0; i<7; i++){
    pinMode(segmentPins[i], OUTPUT);
  }
  
  // 시리얼 모니터 시작 (디버깅용)
  Serial.begin(9600);
  
  // 초기 상태: 파란불 ON, 빨간불 OFF, 세그먼트 OFF
  digitalWrite(blueLed, HIGH);
  digitalWrite(redLed, LOW);
  clearSegment();
}

void loop() {
  // 1. 거리 측정
  long duration, distance;
  
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  duration = pulseIn(echoPin, HIGH);
  // 거리 계산 (cm)
  distance = duration * 0.034 / 2; 
  
  Serial.print("Distance: ");
  Serial.println(distance);

  // 2. 감지 로직
  if (distance > 0 && distance < detectRange) { // 50cm 이내 감지 시
    startSequence(); // 작동 시퀀스 함수 호출
  } else {
    // 평상시 상태 유지
    digitalWrite(blueLed, HIGH);
    digitalWrite(redLed, LOW);
    clearSegment();
  }
  
  delay(100); // 안정적인 측정을 위한 짧은 대기
}

// --- 사용자 정의 함수 ---

// 감지 시 실행되는 전체 시퀀스
void startSequence() {
  Serial.println("Detected! Starting Countdown...");
  
  // 1단계: LED 전환
  digitalWrite(blueLed, LOW);  // 파란불 끄기
  digitalWrite(redLed, HIGH);  // 빨간불 켜기
  
  // 2단계: 카운트다운 (예: 5초부터 0초까지)
  for (int i = 5; i >= 0; i--) {
    displayNumber(i); // 숫자 표시
    delay(1000);      // 1초 대기
  }
  
  // 3단계: 카운트다운 종료 후 소리 재생
  clearSegment(); // 숫자 끄기
  playAlarm();    // 부저 울리기
  
  // 끝나면 다시 평상시로 돌아가기 전 잠시 대기
  delay(1000);
}

// 숫자를 7세그먼트에 표시하는 함수
void displayNumber(int num) {
  for (int i = 0; i < 7; i++) {
    digitalWrite(segmentPins[i], numbers[num][i]);
  }
}

// 7세그먼트 끄는 함수
void clearSegment() {
  for (int i = 0; i < 7; i++) {
    digitalWrite(segmentPins[i], LOW);
  }
}

// 부저 소리 함수
void playAlarm() {
  // 삐- 삐- 삐- 3번 울림
  for(int k=0; k<3; k++){
    tone(buzzer, 1000); // 1000Hz 소리
    delay(200);
    noTone(buzzer);
    delay(200);
  }
}
