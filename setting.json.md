setting.json은 UHBM의 설정을 지정합니다.
|이름|설명|타입|기본값|
|---|---|---|---|
|symbol|원본 파일에서 자동으로 심볼 정보를 가져올지를 지정합니다.|bool|true|
|multiPatternMatch|패턴 매칭 방식 위치 지정 시 일치하는 곳이 둘 이상일 때 처리 방식을 지정합니다.<br>error: 오류를 발생시킵니다.<br>first: 1번째로 일치한 곳에 배치합니다.<br>all: 일치하는 모든 곳에 배치합니다.|string|error|