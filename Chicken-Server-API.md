#Chicken-Server API

##지역의 치킨집과 운영 중 및 폐업 정보 얻기

- Method: GET
- URL: http://119.205.252.243:8080/data/chicken/local/{도}/{시}/{동}
- Result JSON
<code><pre>
    { "summaryChickens" : [ { "rowNum" : int,  <- 식별자
                              "bplcNum" : string,  <- 이름
                              "siteWhlAddr" : string,  <- 주소
                              "rdnWhlAddr" : string,  <- 도로명 주소 } ],
      "address" : string,  <- 입력한 주소
      "openNum" : int,     <- 문 연 통닭집 수
      "closeNum" : int     <- 문 닫은 통닭집 수
    }
</pre></code>

##하위 주소 가져오기

###첫 번째 하위 주소 가져오기

- Method: GET
- URL: http://119.205.252.243:8080/data/address/{도}
- Result JSON

<code><pre>
    [ string ]  <- 문자열 배열
</pre></code>

###두 번째 하위 주소 가져오기

- Method: GET
- URL: http://119.205.252.243:8080/data/address/{도}/{시}
- Result JSON

<code><pre>
    [ string ]  <- 문자열 배열
</pre></code>