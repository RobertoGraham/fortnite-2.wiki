## Acquiring an instance of `FilterableStatisticV2`

### Using `StatisticResource.findAllByAccountId(String, ZonedDateTime, ZonedDateTime)`

```java
final var filterableStatisticV2 = fortnite.statistic()
    .findAllByAccountId(
        fortnite.account()
            .findOneByDisplayName("Ninja")
            .map(Account::accountId)
            .orElseThrow(),
        LocalDateTime.MIN.atZone(ZoneOffset.UTC),
        ZonedDateTime.now(ZoneOffset.UTC)
    )
    .orElseThrow();
```

### Using `StatisticResource.findAllByAccount(Account, ZonedDateTime, ZonedDataTime)`

```java
final var filterableStatisticV2 = fortnite.statistic()
    .findAllByAccount(
        fortnite.account()
            .findOneByDisplayName("Ninja")
            .orElseThrow(),
        LocalDateTime.MIN.atZone(ZoneOffset.UTC),
        ZonedDateTime.now(ZoneOffset.UTC)
    )
    .orElseThrow();
```

### Using `StatisticResource.findAllBySessionAccountId(ZonedDateTime, ZonedDataTime)`

```java
final var filterableStatisticV2 = fortnite.statistic()
    .findAllBySessionAccountId(
        LocalDateTime.MIN.atZone(ZoneOffset.UTC),
        ZonedDateTime.now(ZoneOffset.UTC)
    )
    .orElseThrow();
```

## Filtering an instance of `FilterableStatisticV2`

### Total players outlived on all default modes for gamepad input and keyboard and mouse input

```java
filterableStatisticV2.byInputTypes(InputType.GAMEPAD, InputType.KEYBOARD_AND_MOUSE)
    .byModes("defaultsolo", "defaultduo", "defaultsquad")
    .playersOutlived();
```

### Total players outlived

```java
filterableStatisticV2.playersOutlived();