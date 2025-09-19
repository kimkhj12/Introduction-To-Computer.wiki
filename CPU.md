# CPU 과정(Fetch → Decode → Execute → Store)
## Fetch
1. 프로그램 카운터가 다음 실행할 명령어의 주소를 제공한다.
2. 제어 장치가 해당 주소를 메모리 주소 레지스터에 전달한다.
3. 메모리 버퍼 레지스터가 해당 주소의 명령어를 받아온다.
4. 명령어 레지스터에 명령어를 저장하고, 프로그램 카운터를 증가시킨다.

## Decode
1. 제어 장치가 명령어 레지스터의 명령어를 해독한다.
2. 필요한 연산 종류와 대상 레지스터를 판별한다.
3. 제어 장치가 산술 논리 장치(ALU)와 누산기 레지스터에 제어 신호를 보낸다.
4. 연산 준비를 위해 관련 데이터를 누산기 레지스터에 전달한다.

## Execute
1. ALU가 제어 장치의 신호에 따라 연산을 수행한다.
2. 누산기 레지스터에 저장된 데이터를 ALU가 처리한다.
4. 연산 결과를 누산기 레지스터에 저장한다.

## Store
1. 제어 장치가 결과를 메모리 주소 레지스터에 지정된 위치로 보낸다.
2. 메모리 버퍼 레지스터가 결과 데이터를 받아 저장한다.
3. 누산기 레지스터의 값을 메모리로 전송한다.
4. 제어 장치가 다음 명령어 처리를 위해 Fetch 단계로 이동한다.

# 그림 과정 설명
![image](https://private-user-images.githubusercontent.com/93894416/491487125-244d4c82-1f1e-41d7-b3d1-1c0238ebccb7.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTgyNzI4MzYsIm5iZiI6MTc1ODI3MjUzNiwicGF0aCI6Ii85Mzg5NDQxNi80OTE0ODcxMjUtMjQ0ZDRjODItMWYxZS00MWQ3LWIzZDEtMWMwMjM4ZWJjY2I3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA5MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwOTE5VDA5MDIxNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTEyN2NhMDJiZmQzY2NlYTkyNDUyNjFiMzc2YWZhOGM3MTc1YTZmZDlkMWI4ODZhMmY3NzZmYjk0M2VjOWRjZmUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.q9qZKVdfch1owxeLsXlWnqvUR5RMduhjAxjliSjFD4s)
## 첫 번째 명령어 실행
프로그램 카운터에 저장된 값 100이 있다. 이 주소는 메모리 주소 레지스터로 전달되고, 이 레지스터는 메모리에 있는 값을 가져와 메모리 버퍼 레지스터에 저장한다. 가져온 정보(LOAD[10])는 명령어이므로 명령어 레지스터에 저장된다. 다음 수행해야 할 명령어는 1칸 아래 있으므로 프로그램 카운터에 +1을 하여 101가 저장된다. 명령어 레지스터에 저장된 명령어는 제어 장치로 전달되어 해석된다. LOAD[10]는 10에 해당하는 메모리 주소에 저장된 데이터를 읽어오라는 명령이기에 메모리 주소 레지스터에 10이 입력되고, 메모리 버퍼 레지스터에 해당 주소의 값인 2가 저장된다. 이 값은 데이터이므로 누산기 레지스터에 입력된다.
## 두 번째 명령어 실행
프로그램 카운터에 저장된 101를 가져와 메모리 주소 레지스터에 전달한 후, 해당 주소에 있는 정보를 메모리 버퍼 레지스터에 저장한다. 저장된 정보(ADD[11])는 명령어 레지스터에 저장된 후 제어 장치로 전달되어 해석된다. 또한 프로그램 카운터에 +1을 하여 102가 저장된다. ADD[11]를 실행하기 위해 누산기 레지스터에 저장된 데이터를 ALU에 전달한다. 이후 메모리 주소 레지스터에 11이 입력되고, 11에 해당하는 메모리 주소의 값이 메모리 버퍼 레지스터에 저장된다. 이 값은 데이터이므로 누산기 레지스터에 입력된다. 이후 그 값은 ALU에서 처리되고 결과 값은 다시 누산기 레지스터에 저장된다.
## 세 번째 명령어 실행
프로그램 카운터에 저장된 102는 메모리 주소 레지스터에 전달된다. 해당 메모리 주소의 정보는 메모리 버퍼 레지스터에 저장된다. 저장된 정보(STORE[12])는 명령어이므로 명령어 레지스터에 저장되며 프로그램 카운터에 +1을 하여 103이 된다. STORE[12]는 제어 장치에서 해석되어 명령어 실행을 위해 메모리 주소 레지스터에 12를 저장한다. 또한 명령어에 의해 누산기 레지스터에 입력된 값은 메모리 버퍼 레지스터를 통해 12에 해당하는 메모리 주소에 저장된다.
