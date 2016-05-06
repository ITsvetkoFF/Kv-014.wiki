All custom application exceptions should extend `ApplicationException` and define constructor that accepts message, reason and cause.

```
public class PersistenceException extends ApplicationException {
    protected PersistenceException(String message, ExceptionReason reason, Throwable cause) {
        super(message, reason, cause);
    }
}
```

**Reason** is defined by `ExceptionReason` enum.

```
public enum ExceptionReason {
    SQL_ERROR,
    JDBC_CONNECTION_ERROR;
}
```

All exception instances should be constructed using **exception builder** included in `ApplicationException`.
Example:

```
throw ApplicationException.getBuilderFor(PersistenceException.class)
                .withMessage("message")
                .causedBy(new SQLException())
                .forReason(ExceptionReason.SQL_ERROR)
                .build();
```