```scala

    import scala.math.Ordering._

    val rangeMap = RangeTreeMap.apply[Int, String]

    val rangeKey = RangeKey[Int](lower = 5, upper = 10)
    
    rangeMap.put(rangeKey, "exampleValue")

    val overlappingRangeKey = RangeKey[Int](lower = 7, upper = 18)

    rangeMap.putCoalescing(overlappingRangeKey, "anotherExampleValue")
   
```