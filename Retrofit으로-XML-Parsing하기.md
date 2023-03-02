* 문서 작성 단계: 진행 중

* 배당 순위 정보 공공 Api는 Response의 형식으로 XML만 지원하기 때문에 Converter Factory를 GSON이 아닌 XML을 Parsing하는 다른 것을 사용해야 함
* Android 9이상부터 https 사용을 강제하지만, 이 공공 api는 https를 서버에서 지원하지 않으므로 http 허용하도록 보안 설정 필요