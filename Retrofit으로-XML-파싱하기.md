# Retrofit으로 XML 파싱하기
Berryy의 온보딩 화면과 홈 화면에 들어가는 배당 순위 API는 Response의 형식으로 XML만 지원하기 때문에 컨버터 팩토리로 XML을 파싱하는 `Tikxml` 라이브러리를 사용하였습니다. `Tikxml`은 `GSON`과 사용법이 크게 다르지 않아 금방 익힐 수 있었습니다. 그럼에도 `GSON`과 완전 동일하게 생각하여 `GSON`처럼 사용해선 절대 안 됩니다! 😱 

## data class 정의

> XML can only be deserialized to a concrete type and not a list of types like JSON. In this case, the body type should represent the tag and its children and not List.

XML은 JSON과 달리 List 타입을 역직렬화할 수 없으므로 List를 사용해서 type을 정의하면 안된다고 합니다. 
```xml
<body>
    <items>
        <item>...</item>
        <item>...</item>
    <numOfRows>10</numOfRows>
    <pageNo>1</pageNo>
    <totalCount>990</totalCount>
</body>
``` 
이와 같이 응답이 올 때, 

```kotlin 
@Xml(name = "body")
data class RankBody(
    @Element(name = "items")
    val items: List<Item>,
    @PropertyElement(name = "numOfRows")
    val numOfRows: Int,
    @PropertyElement(name = "pageNo")
    val pageNo: Int,
    @PropertyElement(name = "totalCount")
    val totalCount: Int,
)
```
`GSON`을 사용할 때처럼 정의하면 안됩니다. 저는 이렇게 했다가 오류의 늪에 빠졌습니다.😿 

```kotlin
@Xml(name = "body")
data class RankBody(
    @Element(name = "items")
    val items: Items,
    @PropertyElement(name = "numOfRows")
    val numOfRows: Int,
    @PropertyElement(name = "pageNo")
    val pageNo: Int,
    @PropertyElement(name = "totalCount")
    val totalCount: Int,
)

@Xml(name = "items")
data class Items(
    @Element(name = "item")
    val rankItems: List<Item>
)
```
이렇게 정의해야 오류가 나지 않습니다.

또한, 중첩된 Element일 때는 어노테이션으로 `@Element`을 사용하고, 중첩되지 않을 시 `@PropertyElement`을 사용합니다.

## Retrofit 객체에 Converter Factory 전달

```kotlin
val parser = TikXml.Builder().exceptionOnUnreadXml(false).build()

return Retrofit.Builder()
    .baseUrl(BASE_URL)
    .client(client)
    .addConverterFactory(TikXmlConverterFactory.create(parser))
    .build()
    .create(RankApiClient::class.java)
```

XML이 잘 파싱됩니다.

## 참고한 자료
https://github.com/square/retrofit/issues/2483

https://github.com/Tickaroo/tikxml/blob/master/docs/AnnotatingModelClasses.md