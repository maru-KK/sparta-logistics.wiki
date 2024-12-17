## 문제
`RedisTemplate`를 통해 `Redis`에 데이터를 저장하기에는 성공했으나, 읽어오는 과정에서 역직렬화에 실패했다. <br/>
`Redis`에 저장할 `dto`에 존재하지 않는 필드가 함께 저장되어 역직렬화에 실패했다.
<br/><br/>

## 이유
`Redis`에 `String` 타입의 Json 데이터를 저장하고 읽어오는데 `Jackson` 라이브러리를 사용했다. <br/>
`Jackson` 라이브러리의 직/역직렬화 로직은 빈생성자를 호출한 뒤 `getXxx()`메서드를 통해 수행된다.

```java
@NoArgsConstructor
@AllArgsConstructor
public class ProductCache implements Serializable {

    @Serial
    private static final long serialVersionUID = 1L;
    private static final String KEY_FORMAT = "product:%d";

    private Long id;
    private Long hubId;
    private Long companyId;
    private Integer quantity;
    private String name;

        // ...

    public String getKey() {
        return String.format(KEY_FORMAT, id);
    }
}
```
문제는 해당 코드의 `getKey()`라는 메서드이다. <br/>
`Jackson` 라이브러리의 직렬화 방식에 따라 `getKey()` 메서드를 호출하여 반환되는 값을 `key`라는 키에 저정한 것이다.
> "key" : "product:1"

<br/><br/>

## 해결 방법
`getKey()` 메서드를 `key()`로 변경하여 문제를 해결했다.
<br/><br/>

## 결론
jackson을 통한 직/역직렬화를 위해선 빈생성자와 getter가 강제된다. <br/>
이는 객체의 캡슐화를 해칠 수 있는 우려가 있기에 도메인 객체를 직렬화하는 경우 사용을 고려해야 한다. <br/>
jackson을 사용하여 직렬화 / 역직렬화를 수행한다면 도메인 객체가 아닌 dto를 통해 동작하도록 하자.
<br/><br/>

[상세 자료 블로그 링크](https://hyunsb.tistory.com/entry/RedisTempate-Jackson-%EB%8F%99%EC%8B%9C-%EC%82%AC%EC%9A%A9-%EC%8B%9C-%EB%B0%9C%EC%83%9D%ED%95%A0-%EC%88%98-%EC%9E%88%EB%8A%94-%EB%AC%B8%EC%A0%9C)