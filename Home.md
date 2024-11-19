**Steps to Create a DataFrame from a List of Values**
// Create a DataFrame from a Sequence
val data = Seq(
  (1, "Alice", 29),
  (2, "Bob", 35),
  (3, "Cathy", 27)
)

val df = data.toDF("id", "name", "age")
--------------------------------------------------------
// List of values
val data = List(1, 2, 3, 4, 5)
// Convert to DataFrame
val df = data.toDF("value")
--------------------------------------------------------
val data = List(
  (1, "Alice", 25),
  (2, "Bob", 30),
  (3, "Cathy", 28)
)
// Convert to DataFrame with column names
val df = data.toDF("id", "name", "age")
-------------------------------------------------------
// List of data
val data = List(
  Row(1, "Alice", 25),
  Row(2, "Bob", 30),
  Row(3, "Cathy", 28)
)

// Define schema explicitly
val schema = StructType(Array(
  StructField("id", IntegerType, nullable = false),
  StructField("name", StringType, nullable = true),
  StructField("age", IntegerType, nullable = true)
))

// Create an RDD from the list
val rdd = spark.sparkContext.parallelize(data)

// Create DataFrame using schema
val df = spark.createDataFrame(rdd, schema)
--------------------------------------------------------

**Selecting columns**

// Simple column selection
df.select("col1", "col2").show()
--------------------------------------------------------
// Using column expressions
import org.apache.spark.sql.functions._
df.select(col("col1"), col("col2"), expr("col3 * 2").alias("double_col3")).show()
--------------------------------------------------------
df.select('col1, 'col2).show()
--------------------------------------------------------
df.select($"col1", $"col2").show()
--------------------------------------------------------


