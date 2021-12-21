**_잊어버리기 전에 머리속 기억을 일단  적어두고 나중에 정리할 예정_**
<br /><br /><br /><br /><br />




전체 리스트 조회에 lambda - dynamodb 를 적용하려고 확인했던 사항을 정리해보고자 한다.<br />

----------------------
**Work List**
1. 게시글 추가/수정시 캐싱DB도 추가/수정.
> 수정은 이미지, 제목, 날짜, 장소에 한해서 반영.
2. 게시글 삭제시 캐싱DB도 삭제.
3. 기본 조회시 pagination.
4. 날짜, 장소에 대해서 filter.
5. 날짜 기준으로 정렬.(option)


----------------------
**Problem List**

1. `the provided key element does not match the schema`  
GetItem 로 조회시 위 오류가 발생한다면 파티션키 및 정렬키도 모두 조건에 추가해야 한다.
Query 함수로는 파티션키만 조건을 추가하여 조회하는 것이 가능하다.



2. `Query 함수에서 특정 pk 이전/이후 데이터 조회 불가`  
Query 함수로는 파티션키와 = 연산을 통해서만 조회가 가능했다.(스키마 구조에 정렬키는 없었다.)



3. `ExecuteStatement(PartiQL) 에는 Limit 제한을 줄 수 없다.`  
직접 쿼리를 구성하여 DynamoDB 에서 데이터를 가져올 수 있어서 제약 사항이 없는 편이다. 그러나 데이터를 가져올 때 limit 을 줄 수 없다.


4. `Scan 함수는 [선] Limit - [후] FilterExpression 이다.`  
특정 조건에 부합한 데이터 결과 n 개 추출할 생각으로 scan 함수를 쓰기 힘들다.  



**References**<br />

[테이블에서 데이터 읽을 때의 주요 차이점](https://docs.aws.amazon.com/ko_kr/amazondynamodb/latest/developerguide/SQLtoNoSQL.ReadData.html)  
[AWS SDK for JavaScript를 사용하여 DynamoDB에서 데이터 쿼리 및 스캔](https://docs.aws.amazon.com/ko_kr/amazondynamodb/latest/developerguide/GettingStarted.NodeJs.04.html)

