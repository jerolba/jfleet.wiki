In MySQL [LOAD DATA](https://dev.mysql.com/doc/refman/5.7/en/load-data.html) command, data-interpretation, duplicate-key errors or foreign key errors become warnings and the operation continues until finish the whole data. **Rows with errors are discarded and no SQLException is thrown by database or JDBC driver**.

**If your business logic is sensitive to these errors you can configure JFleet to detect when some row 
is missing and throw an exception**:

```java
import org.jfleet.mysql.LoadDataConfiguration;
import static org.jfleet.mysql.LoadDataConfiguration.LoadDataConfigurationBuilder;

LoadDataConfiguration config = from(Employee.class)
        .errorOnMissingRow(true);
        .build();

BulkInsert<Employee> bulkInsert = new LoadDataBulkInsert<>(config);
try {
    bulkInsert.insertAll(connection, employeesWithForeignKeyError);
} catch (JFleetException e) {
    logger.info("Expected error on missed FK");
}
```
