# Data oriented programming

Główne zalety stosowania ADT
Eliminacja nielegalnych stanów: Zamiast jednej klasy z polami idTransakcji, powodBledu i kodBledu (gdzie połowa pól jest zawsze null), tworzysz osobne typy dla każdego przypadku.

### Wyjatki

Zamiast rzucac wyjatki, ktore sa kosztowne wydajnosciow i tworza dodatkowy kod, stworzyc typ ktore ta informajce beda przekazywac dalej wzorzec RESULT.
Zamiast przerywać wykonanie programu wyjątkiem, metoda zwraca obiekt typu sumarycznego (Sum Type), który reprezentuje sukces albo konkretny rodzaj błędu.

public sealed interface WynikPlatnosci {
record Sukces(String idTransakcji, double kwota) implements WynikPlatnosci {}
record BrakSrodkow(double brakujacaKwota) implements WynikPlatnosci {}
record BladAutoryzacji(String powod) implements WynikPlatnosci {}
}


public class ProcesorPlatnosci {

    public WynikPlatnosci przetworzPlatnosc(double saldo, double kwota, boolean czyKartaAktywna) {
        if (!czyKartaAktywna) {
            return new WynikPlatnosci.BladAutoryzacji("Karta jest zablokowana");
        }
        if (saldo < kwota) {
            return new WynikPlatnosci.BrakSrodkow(kwota - saldo);
        }
        
        String id = "TX-" + System.currentTimeMillis();
        return new WynikPlatnosci.Sukces(id, kwota);
    }
}


public class Main {
public static void main(String[] args) {
ProcesorPlatnosci procesor = new ProcesorPlatnosci();
WynikPlatnosci wynik = procesor.przetworzPlatnosc(100.0, 150.0, true);

        String komunikat = switch (wynik) {
            case WynikPlatnosci.Sukces(var id, var kwota) -> 
                "Płatność udana! ID: " + id + ", Kwota: " + kwota;
            case WynikPlatnosci.BrakSrodkow(var brak) -> 
                "Odrzucono: brakuje " + brak + " PLN.";
            case WynikPlatnosci.BladAutoryzacji(var powod) -> 
                "Błąd autoryzacji: " + powod;
        };

        System.out.println(komunikat);
    }
}

Dla API
public sealed interface OdpowiedzApi<T> permits Sukces, BladWalidacji, BladSieci, BrakAutoryzacji {}

public record Sukces<T>(T dane) implements OdpowiedzApi<T> {}
public record BladWalidacji<T>(List<String> bledyPol) implements OdpowiedzApi<T> {}
public record BladSieci<T>(String komunikat, int kodHttp) implements OdpowiedzApi<T> {}
public record BrakAutoryzacji<T>() implements OdpowiedzApi<T> {}

public String pobierzProfilUzytkownika(String token) {
OdpowiedzApi<String> odpowiedz = wywolajZewnetrznySerwis(token);

    return switch (odpowiedz) {
        case Sukces(var dane) -> "Witaj, " + dane;
        case BladWalidacji(var bledy) -> "Popraw formularz: " + String.join(", ", bledy);
        case BladSieci(var msg, var kod) -> "Problem z serwerem (" + kod + "): " + msg;
        case BrakAutoryzacji() -> "Zaloguj się ponownie.";
    };
}

GENERYCZNY TYP Result<T, E>

import java.util.function.Function;

public sealed interface Result<T, E> {
record Success<T, E>(T value) implements Result<T, E> {}
record Failure<T, E>(E error) implements Result<T, E> {}

    // Metody fabrykujące dla czytelności
    static <T, E> Result<T, E> success(T value) {
        return new Success<>(value);
    }

    static <T, E> Result<T, E> failure(E error) {
        return new Failure<>(error);
    }

    // Transformuje wartość sukcesu (np. String -> User), pomija błąd
    default <U> Result<U, E> map(Function<? super T, ? extends U> mapper) {
        return switch (this) {
            case Success<T, E>(var val) -> Result.success(mapper.apply(val));
            case Failure<T, E>(var err) -> Result.failure(err);
        };
    }

    // Łączy kolejne operacje, które same mogą zwrócić Result (klucz do ROP!)
    default <U> Result<U, E> flatMap(Function<? super T, ? extends Result<U, E>> mapper) {
        return switch (this) {
            case Success<T, E>(var val) -> mapper.apply(val);
            case Failure<T, E>(var err) -> Result.failure(err);
        };
    }
}

Definicja błędów domenowych (ADT)
Wspólny typ błędu dla całego procesu (np. rejestracji użytkownika):

public sealed interface BladRejestracji {
record NiepoprawnyEmail(String email) implements BladRejestracji {}
record ZaSlabeHaslo(String powod) implements BladRejestracji {}
record UzytkownikJuzIstnieje(String email) implements BladRejestracji {}
}

Poszczególne kroki biznesowe

public class SerwisRejestracji {

    record DaneWejsciowe(String email, String haslo) {}
    record ZwalidowaneDane(String email, String haslo) {}
    record Uzytkownik(String id, String email) {}

    public Result<DaneWejsciowe, BladRejestracji> walidujEmail(DaneWejsciowe dane) {
        if (dane.email() == null || !dane.email().contains("@")) {
            return Result.failure(new BladRejestracji.NiepoprawnyEmail(dane.email()));
        }
        return Result.success(dane);
    }

    public Result<ZwalidowaneDane, BladRejestracji> walidujHaslo(DaneWejsciowe dane) {
        if (dane.haslo() == null || dane.haslo().length() < 8) {
            return Result.failure(new BladRejestracji.ZaSlabeHaslo("Minimum 8 znaków"));
        }
        return Result.success(new ZwalidowaneDane(dane.email(), dane.haslo()));
    }

    public Result<Uzytkownik, BladRejestracji> zapiszWBazie(ZwalidowaneDane dane) {
        if (dane.email().equals("admin@test.pl")) {
            return Result.failure(new BladRejestracji.UzytkownikJuzIstnieje(dane.email()));
        }
        return Result.success(new Uzytkownik("USR-123", dane.email()));
    }
}


Łączenie w łańcuch (Railway Oriented Programming)
public class Main {
public static void main(String[] args) {
var serwis = new SerwisRejestracji();
var dane = new SerwisRejestracji.DaneWejsciowe("jan@kowalski.pl", "123"); // za krótkie hasło

        // Przepływ danych przez "tory"
        Result<String, BladRejestracji> wynikKoncowy = serwis.walidujEmail(dane)
                .flatMap(serwis::walidujHaslo)      // wykona się, bo email jest OK
                .flatMap(serwis::zapiszWBazie)      // POMINIĘTE! Hasło zwróciło Failure
                .map(user -> "Witaj, " + user.email() + "! Twoje ID: " + user.id()); // POMINIĘTE!

        // Ostateczne rozpakowanie wyniku na samym końcu
        String komunikat = switch (wynikKoncowy) {
            case Result.Success(var wiadomosc) -> wiadomosc;
            case Result.Failure(BladRejestracji.NiepoprawnyEmail(var e)) -> "Błędny format email: " + e;
            case Result.Failure(BladRejestracji.ZaSlabeHaslo(var p)) -> "Słabe hasło: " + p;
            case Result.Failure(BladRejestracji.UzytkownikJuzIstnieje(var e)) -> "Konto " + e + " już istnieje.";
        };

        System.out.println(komunikat); // Wynik: Słabe hasło: Minimum 8 znaków
    }
}

Brak efektów ubocznych przy błędach: Jeśli walidujHaslo zwróci błąd, zapiszWBazie w ogóle nie zostanie wywołane.

## Maszyna stanów (cykl życia zamówienia)

Zamiast jednej wielkiej klasy Zamowienie z wieloma polami null i enumem Status, każdy stan przechowuje tylko te dane, które mają w nim sens.

import java.time.Instant;
import java.util.List;

public sealed interface Zamowienie permits Koszyk, Oplacone, Wyslane, Anulowane {}

// 1. W koszyku są tylko produkty
public record Koszyk(List<String> produkty) implements Zamowienie {}

// 2. Opłacone zamówienie ma już ID płatności i kwotę
public record Oplacone(List<String> produkty, String idPlatnosci, double kwota) implements Zamowienie {}

// 3. Wysłane zamówienie zyskuje numer listu przewozowego
public record Wyslane(List<String> produkty, String numerPrzesylki) implements Zamowienie {}

// 4. Anulowane przechowuje tylko powód i czas
public record Anulowane(String powod, Instant dataAnulowania) implements Zamowienie {}


public Zamowienie wyslijZamowienie(Zamowienie obecnyStan, String numerPrzesylki) {
return switch (obecnyStan) {
case Oplacone(var produkty, _, _) -> new Wyslane(produkty, numerPrzesylki);
case Koszyk _ -> throw new IllegalStateException("Nie można wysłać nieopłaconego koszyka!");
case Wyslane _ -> obecnyStan; // Już wysłane, nic nie rób
case Anulowane(var powod, _) -> throw new IllegalStateException("Zamówienie anulowane: " + powod);
};
}

## Modelowanie domeny biznesowej

Gdy reguły biznesowe zależą od wybranej opcji, ADT pozwala uniknąć dziedziczenia i skomplikowanych wzorców (np. Wizytatora), trzymając dane i logikę w pełnej separacji.

public sealed interface MetodaPlatnosci permits Karta, Blik, PrzelewTradycyjny {}

public record Karta(String numer, String dataWaznosci, String cvv) implements MetodaPlatnosci {}
public record Blik(String kodSzesciocyfrowy) implements MetodaPlatnosci {}
public record PrzelewTradycyjny(String numerKonta, String tytulPrzelewu) implements MetodaPlatnosci {}

public double obliczProwizje(MetodaPlatnosci metoda, double kwota) {
return switch (metoda) {
// Karta ma 1.5% prowizji, ale minimum 1 zł
case Karta(_, _, _) -> Math.max(1.0, kwota * 0.015);

        // BLIK jest darmowy powyżej 50 zł (użycie strażnika 'when')
        case Blik _ when kwota > 50.0 -> 0.0;
        case Blik _ -> 0.50;
        
        // Przelew zawsze darmowy
        case PrzelewTradycyjny(_, _) -> 0.0;
    };
}


