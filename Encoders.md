# Implemented Shape encoders

Here is the list of currently implemented Shape encoders.

## Type names

```scala 
  def typeNamesShapeEncoder[A](
    implicit 
    ev: TypeNameShapeEncoder[A]
  ): ShapeEncoder[String, A]
```

Shapes encoded by this encoder have `String` meta type. Meta contains string representation of types:

- for primitive type it's just names of this types
```scala
typeNamesShapeEncoder[Int].encode 
// IntShape("Int")
```

- for products the name of class
```scala
case class A(i: Int)
typeNamesShapeEncoder[A].encode
// ProductShape("A", List(IntShape("Int")))
```

- for coproducts the name of trait
```scala
sealed trait T
case class A(i: Int)
typeNamesShapeEncoder[T].encode
// CoproductShape(
//   "T", 
//   List(
//     ProductShape("A", List(IntShape("Int")))
//   )
// )
```

- for list
```scala
typeNamesShapeEncoder[List[Int]].encode 
// ListShape("List[Int]", List(IntShape("Int")))
```

## Names

## Values

## Annotations

## Empty
