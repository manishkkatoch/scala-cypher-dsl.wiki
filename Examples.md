# Examples
[Patterns](#patterns)  
[Clauses](#clauses)    
⎿ [MATCH](#match)  
⎿ [OPTIONAL MATCH](#optional-match)  
⎿ [RETURN](#return)   
⎿ [WITH](#with)  
⎿ [ORDER BY](#order-by)  
⎿ [SKIP](#skip--limit)  
⎿ [LIMIT](#skip--limit)  
⎿ [CREATE](#create)  
⎿ [MERGE](#merge)  
⎿ [DELETE](#delete)  
⎿ [SET](#set)  
[Operators](#operators)  
***

## Patterns

#### specific node or relation e.g match John Doe
no special pattern is required, it is the instance of case class itself.
```scala
val johnDoe = Person(id=1000, name="John Doe",age=20)
cypher.MATCH(johnDoe)
```

#### specific node or relation but only for a property or set of properties
such case classes are enriched implicitly and provide apply method which takes 1 or more symbols.
```scala
//MATCH John Doe for name
cypher.MATCH(johnDoe('name))

//MATCH John Doe for name and age
cypher.MATCH(johnDoe('name, 'age))
```
#### any node of a particular type e.g. match any Person
```scala
val anyPerson = any[Person]
cypher.MATCH(anyPerson)
```
#### any node of a any type
```scala
val anything = anyNode
cypher.MATCH(anything)
```
#### any relation of a particular type
```scala
val anyWorksInRelation = anyRel[WorksIn]
cypher.MATCH(anyWorksInRelation)
```
#### any relation of any type
```scala
val anything = anyRelation
cypher.MATCH(anything)
```
#### path patterns

You can use above defined patterns to make relationship paths. consider below as an example of path
```scala
//any person who works in same dept as JohnDoe
val colleague = johnDoe --> any[Department] <-| worksIn |- any[Person]
```
an important point to note is since we are going to work in type safe way and only with instances, we should avoid inline instance creation. The above example is better rewritten as
```scala
val anyDepartment = any[Department]
val anyPerson = any[Person]
val colleague = johnDoe --> anyDepartment <-| worksIn |- anyPerson

//with this we ensure that we are returning right identifier whenever we return like below
val result = cypher.MATCH(colleague).RETURN(anyPerson)
```
Below are tested paths where `A`, `B` and `C` are either of `case class`,`any[T]`,`anyRel[T]`,`anyNode` or `anyRelation` and {} indicates at-least one property is selected (when `A`,`B` or `C` is `case class`).
```scala 
A -- B
A -- B{}
A{} -- B
A{} -- B{}
A --> B
A --> B{}
A{} --> B
A{} --> B{}
A <-- B
A <-- B{}
A{} <-- B
A{} <-- B{}
A -[C]- B
A -[C|D]- B
A{} -[C]- B{}
A -[C {}]- B
A{} -[C {}]- B{}
A -[C]-> B
A{} -[C]-> B{}
A -[C {}]-> B
A{} -[C {}]-> B{}
A <-[C]- B
A{} <-[C]- B{}
A <-[C {}]- B
A{} <-[C {}]- B{}
(A)-[R]-(B)-[R2]-(A2)
(A)-[R]->(B)-[R2]->(A2)
(A)<-[R]-(B)<-[R2]-(A2)
(A)<-[R]-(B)-[R2]->(A2)
(A)-[R]->(B)<-[R2]-(A2)
(A)<-[R]-(B)<-[R2]-(A2)-->(C)
A -[*1..3]- B
A -[*1]- B
A -[*]- B
A -[C*]- B
A -[C*1]- B
A -[C*1..3]- B
A -[C{}*]- B
A -[C{}*1]- B
A -[C{}*1..3]- B
A{} -[*1..3]- B{}
A{} -[*1]- B{}
A{} -[*]- B{}
A{} -[C*1..3]- B{}
A{} -[C*1]- B{}
A{} -[C*]- B{}
A{} -[C{}*1..3]- B{}
A{} -[C{}*1]- B{}
A{} -[C{}*]- B{}
```

## Clauses

#### MATCH
match a particular path or a node.
```scala
cypher
  .MATCH(johnDoe)
  .MATCH(johnDoe -| worksIn |-> anyDept)
  .RETURN(anyDept)
  .toQuery()
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
MATCH (a0)-[a1:WORKS_IN]->(a2:Department)
RETURN a2
*/
```
#### OPTIONAL MATCH
match optionally a particular path or a node.
```scala
cypher
  .MATCH(johnDoe)
  .OPTIONAL_MATCH(johnDoe -| worksIn |-> anyDept)
  .RETURN(anyDept)
  .toQuery()
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
OPTIONAL MATCH (a0)-[a1:WORKS_IN]->(a2:Department)
RETURN a2
*/
```
#### RETURN
returns multiple node/relations or any attributes of the same. Also allows aliasing the identifier.
```scala
cypher
  .MATCH(johnDoe)
  .MATCH(johnDoe -| worksIn |-> anyDept)
  .RETURN(johnDoe('name), anyDept -> "department")
  .toQuery()
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
MATCH (a0)-[a1:WORKS_IN]->(a2:Department)
RETURN a0.name,a2 as department
*/
```
#### WITH
allows query scoping. Allows aliasing of identifiers and updates the context to use the same going forward.
```scala
cypher
  .MATCH(johnDoe)
  .MATCH(johnDoe -| worksIn |-> anyDept)
  .WITH(johnDoe, Distinct(anyDept -> "department"))
  .RETURN(johnDoe('name) -> "name", anyDept)
  .toQuery(new Context())
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
MATCH (a0)-[a1:WORKS_IN]->(a2:Department)
WITH a0,DISTINCT a2 as department
RETURN a3.name as name,department
*/
```
#### ORDER BY
allows ordering of result (ascending or descending).
```scala
cypher
  .MATCH(johnDoe)
  .MATCH(johnDoe -| worksIn |-> anyDept)
  .WITH(johnDoe, Distinct(anyDept -> "department"))
  .RETURN(johnDoe('name) -> "name", anyDept)
  .ORDER_BY(anyDept)
  .toQuery(new Context())
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
MATCH (a0)-[a1:WORKS_IN]->(a2:Department)
WITH a0,DISTINCT a2 as department
RETURN a3.name as name,department
ORDER BY department
*/
```
#### SKIP / LIMIT
allows scoping for results.
```scala
cypher
  .MATCH(johnDoe)
  .MATCH(johnDoe -| worksIn |-> anyDept)
  .SKIP(5)
  .LIMIT(10)
  .ORDER_BY(anyDept)
  .toQuery(new Context())
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
MATCH (a0)-[a1:WORKS_IN]->(a2:Department)
SKIP 5
LIMIT 10
ORDER BY a2
*/
```
#### CREATE
create a node/relationship.
```scala
cypher
  .CREATE(johnDoe)
  .RETURN(johnDoe)
  .toQuery()
/*
CREATE (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
RETURN a0
*/
```
#### MERGE
merges a node/relationship.
```scala
cypher
  .MATCH(johnDoe)
  .MATCH(scienceDept)
  .MERGE(johnDoe -| worksIn |-> scienceDept)
  .RETURN(worksIn)
  .toQuery()
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
MATCH (a1:Department {id: {a1_id},name: {a1_name}})
MERGE (a0)-[a2:WORKS_IN]->(a1)
RETURN a2
*/
```
#### DELETE
deletes a node/relationship.`DETACH DELETE` detaches all relationships before deletion.
```scala
cypher
  .MATCH(johnDoe -| anyWorksIn |-> scienceDept)
  .DELETE(anyWorksIn)
  .toQuery()
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})-[a1:WORKS_IN]->(a2:Department {id: {a2_id},name: {a2_name}})
DELETE a1
*/

cypher
  .MATCH(johnDoe)
  .DETACH_DELETE(johnDoe)
  .toQuery()
/*
MATCH (a0:Person {id: {a0_id},name: {a0_name},age: {a0_age}})
DETACH DELETE a0
*/
```
#### SET
sets property of a node/relation or node/relation itself. 
```scala
//set age of John Doe to 35, and nationality as Latvian.
cypher
  .MATCH(johnDoe('name))
  .SET(johnDoe('age) -> 35, johnDoe('nationality) -> "Latvia")
  .toQuery()
/*
MATCH (a0:Person {name: {a0_name}})
SET a0.age = {a0_age},a0.nationality = {a0_nationality}
*/

//set John Doe node as a whole
cypher
  .MATCH(johnDoe('name))
  .SET(johnDoe, List(johnDoe('age) -> 35, johnDoe('nationality) -> "Latvia"))
  .toQuery()
/*
MATCH (a0:Person {name: {a0_name}})
SET a0 = {a0.age = {a0_age},a0.nationality = {a0_nationality}}
*/
```
## Operators
#### DISTINCT

Currently, supported by `WITH` and `RETURN` clauses only. modifies the context to use the alias as the new identifier.

```scala
cypher
  .MATCH(johnDoe -| worksIn |-> anyDept)
  .WITH(Distinct(anyDept -> "depts"))
  .RETURN(anyDept)


```