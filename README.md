Spill av inntektsmelding
========================

Tar vare på alle inntektsmeldinger som kommer inn, og spiller dem av på nytt når Spleis ber om det.

## Hva appen gjør

- Lagrer alle inntektsmeldinger og holder rede på om Spleis har håndtert dem. Det er Spleis som avgjør om en inntektsmelding er håndtert.
- Når Spleis trenger inntektsmelding for en vedtaksperiode, finner appen de uhåndterte inntektsmeldingene fra samme arbeidsgiver som passer til perioden, og sender dem til Spleis på nytt.
- I dev sletter appen personer når testdata ryddes bort.

## Integrasjoner

- **Mottar** inntektsmeldinger fra Spedisjon og meldinger fra Spleis om håndterte inntektsmeldinger og om behov for å spille av inntektsmeldinger, på rapiden.
- **Sender** inntektsmeldingene som skal spilles av, til Spleis på rapiden.

## Biblioteket `matching`

Modulen `matching` inneholder reglene for hvilke inntektsmeldinger som passer til en vedtaksperiode. Den publiseres som et eget bibliotek, og Spleis bruker det i testene sine.

### Teste endringer i `matching` lokalt i Spleis

Slik tester du endringer i `matching` lokalt i Spleis uten å deploye spill-av-im:

```bash
# Til info: skriver ut tasks som er tilgjengelige i matching-modulen
gradle :matching:tasks

# Bygger modulen og legger den i ditt lokale Maven-repo (.m2/repository)
gradle :matching:publishToMavenLocal -Pversion=<fyll-inn-min-versjon-her>

# I Spleis må du huske å:
# 1. legge til mavenLocal() som repository i build.gradle.kts
# 2. bruke <fyll-inn-min-versjon-her>-versjonen av matching-biblioteket
```

# Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

## For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #sykepenger-værsågod.
