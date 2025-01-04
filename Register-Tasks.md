# Simple Closure
TaskId will be the method name.
```java
@Bean
SpringBeanTask<String> task1() {
    return (String state) -> {
        // DO STUFF
    };
}
```

# Define a closure which has a transactional workload

This closure will we wrapped in the default `TransactionalTempalte`
```java
@Bean("transactionalClosure")
TransactionalTask<String> transactionalClosure(PersonRepository personRepository) {
    return name -> {
        personRepository.save(new PersonBE(name + "foo"));
        personRepository.save(new PersonBE(name + "bar"));
    };
}
```

# Override the interface
TaskId will be the method name.
```java
@Bean
SpringBeanTask<String> task2() {
    return new SpringBeanTask<String>() {
        @Override
        public void accept(String state) {
            // DO STUFF
        }
        // gives you access to more customizations
        @Override
        public RetryStrategy retryStrategy() {
            return RetryStrategy.NO_RETRY;
        }
    };
}
```
# Define a Bean class
```java
@Component(Task3.NAME)
@RequiredArgsConstructor
public class Task3 implements SpringBeanTask<String> {
    public static final String NAME = "task3";
    private final FooService fooService;

    @Override
    public void accept(String state) {
        // DO STUFF
    }
}
```