# Logging in with an account that has 2FA enabled

**Note: If you have successfully logged in using 2FA with your device ID before, you should log in without 2FA on next login and supply the same device ID. The internally created device ID is unique to your network card**

## Using internally created device ID

```java
import io.github.robertograham.fortnite2.implementation.DefaultFortnite.Builder;
import io.github.robertograham.fortnite2.implementation.EpicGamesErrorException;

import java.io.IOException;
import java.util.Scanner;

public final class Main {

    public static void main(final String[] args) {
        try (final var fortnite = Builder.newInstance("epicGamesEmailAddress", "epicGamesPassword")
            .build()) {
            System.out.println("Normal auth success!");
        } catch (final EpicGamesErrorException exception) {
            if ("errors.com.epicgames.common.two_factor_authentication.required".equals(exception.type())
                && exception.jsonObject()
                .isPresent()) {
                final var challengeString = exception.jsonObject()
                    .map((final var jsonObject) -> jsonObject.getString("challenge", null))
                    .orElseThrow();
                System.out.print("Supply 2FA code: ");
                try (
                    final var scanner = new Scanner(System.in);
                    final var fortnite = Builder.newInstance("", "")
                        .setTwoFactorAuthChallengeAndCodePair(challengeString, scanner.next())
                        .build()
                ) {
                    System.out.println("2FA success!");
                } catch (final IOException ioException) {
                    ioException.printStackTrace();
                }
            }
        } catch (final IOException exception) {
            exception.printStackTrace();
        }
    }
}
```

## Using your own device ID


```java
import io.github.robertograham.fortnite2.implementation.DefaultFortnite.Builder;
import io.github.robertograham.fortnite2.implementation.EpicGamesErrorException;

import java.io.IOException;
import java.util.Scanner;

public final class Main {

    public static void main(final String[] args) {
        final var deviceId = "myDeviceId";
        try (final var fortnite = Builder.newInstance("epicGamesEmailAddress", "epicGamesPassword")
            .setDeviceId(deviceId)
            .build()) {
            System.out.println("Normal auth success!");
        } catch (final EpicGamesErrorException exception) {
            if ("errors.com.epicgames.common.two_factor_authentication.required".equals(exception.type())
                && exception.jsonObject()
                .isPresent()) {
                final var challengeString = exception.jsonObject()
                    .map((final var jsonObject) -> jsonObject.getString("challenge", null))
                    .orElseThrow();
                System.out.print("Supply 2FA code: ");
                try (
                    final var scanner = new Scanner(System.in);
                    final var fortnite = Builder.newInstance("", "")
                        .setDeviceId(deviceId)
                        .setTwoFactorAuthChallengeAndCodePair(challengeString, scanner.next())
                        .build()
                ) {
                    System.out.println("2FA success!");
                } catch (final IOException ioException) {
                    ioException.printStackTrace();
                }
            }
        } catch (final IOException exception) {
            exception.printStackTrace();
        }
    }
}
```
