### * Create/Add(Post) : create new product
![create](https://github.com/or8ro/WebFramework2/blob/master/create.png)

***

### * Get full list of products
![getFull](https://github.com/or8ro/WebFramework2/blob/master/getFull2.png)
모든 product리스트 조회

***

### * get detail of product with id=N
![getDetail](https://github.com/or8ro/WebFramework2/blob/master/getDetail1.png)
ID가 11인 product 조회

***

### * Fetch all products of a category
![fetch](https://github.com/or8ro/WebFramework2/blob/master/FetchAllCategory.png)
clothing 카테고리의 모든 products

***


### * Update(PUT) : modify values of product with id=N
id가 9인 product의 상품명 수정(A라인SK -> H라인SK)
![update](https://github.com/or8ro/WebFramework2/blob/master/UpdatePut.png)
수정 결과
![update](https://github.com/or8ro/WebFramework2/blob/master/updatePutResult.png)

***

### * Delete : delete product with id =N
id가 7인 products 삭제
![delete](https://github.com/or8ro/WebFramework2/blob/master/delete.png)
삭제 결과(id=7 product삭제 확인)
![delete](https://github.com/or8ro/WebFramework2/blob/master/deleteResult.png)

***

### * actuator를 활용하여 Products REST API에 대한 URL Mapping 정보
spring-boot-starter-actuator dependency를 pom.xml에 추가  
http://loacalhost:9090/actuator/mappings url을 통해 mpping 정보를 확인 할 수 있다.
![actuator](https://github.com/or8ro/WebFramework2/blob/master/actuator1.png)

결과
![actuator](https://github.com/or8ro/WebFramework2/blob/master/actuatorResult.png)