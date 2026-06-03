# Nicoma LLM Assistant - dokumentacja

> Dodatek funkcjonalny do systemu **enova365** umożliwiający podpięcie promptów do OpenAI API pod niemal dowolny obiekt biznesowy i otrzymywanie odpowiedzi bezpośrednio w systemie.

---

## Spis treści

- [Nicoma LLM Assistant - dokumentacja](#nicoma-llm-assistant---dokumentacja)
  - [Spis treści](#spis-treści)
  - [1. Wymagania i konfiguracja wstępna](#1-wymagania-i-konfiguracja-wstępna)
  - [2. Konfiguracja systemowa](#2-konfiguracja-systemowa)
  - [3. Lista Promptów (NCMA\_Prompty)](#3-lista-promptów-ncma_prompty)
    - [3.1 Typy pól tabeli NCMA\_Prompt](#31-typy-pól-tabeli-ncma_prompt)
    - [3.2 Typy promptów (PromptType)](#32-typy-promptów-prompttype)
    - [3.3 Sekcja Code - algorytm w C#](#33-sekcja-code---algorytm-w-c)
      - [Jak działa sekcja Code?](#jak-działa-sekcja-code)
      - [Metody wirtualne do nadpisania](#metody-wirtualne-do-nadpisania)
      - [Przykładowy algorytm (szablon)](#przykładowy-algorytm-szablon)
      - [Pomocnicze metody statyczne](#pomocnicze-metody-statyczne)
      - [Dostęp do konfiguracji z kodu](#dostęp-do-konfiguracji-z-kodu)
  - [4. Dziennik zapytań (NCMA\_LLMARequest)](#4-dziennik-zapytań-ncma_llmarequest)
    - [4.1 Typy pól tabeli NCMA\_LLMARequest](#41-typy-pól-tabeli-ncma_llmarequest)
    - [4.2 Statusy zapytań (RequestStatus)](#42-statusy-zapytań-requeststatus)
  - [5. Tryb synchroniczny i asynchroniczny - Response API](#5-tryb-synchroniczny-i-asynchroniczny---response-api)
    - [5.1 Tryb synchroniczny](#51-tryb-synchroniczny)
    - [5.2 Tryb asynchroniczny](#52-tryb-asynchroniczny)
      - [Krok 1 - Wysłanie zapytania (akcja „Asystent LLM")](#krok-1---wysłanie-zapytania-akcja-asystent-llm)
      - [Krok 2 - Pobranie odpowiedzi (akcja „Pobierz odpowiedź")](#krok-2---pobranie-odpowiedzi-akcja-pobierz-odpowiedź)
      - [Porównanie trybów](#porównanie-trybów)
  - [6. Obsługa asystentów OpenAI](#6-obsługa-asystentów-openai)
  - [7. Akcje dostępne dla użytkownika](#7-akcje-dostępne-dla-użytkownika)
  - [8. Klucz API - plik .env](#8-klucz-api---plik-env)
  - [9. Obsługa załączników i obrazów](#9-obsługa-załączników-i-obrazów)
  - [10. Wskazówki i dobre praktyki](#10-wskazówki-i-dobre-praktyki)

---

## 1. Wymagania i konfiguracja wstępna

- Zainstalowany i aktywny dodatek **Nicoma.LLMAssistant** w enova365.
- Aktywna licencja modułu (weryfikowana automatycznie przy każdej akcji).
- Opcjonalnie: Klucz API do OpenAI przechowywany jako załącznik globalny w formacie `.env` (patrz [rozdział 8](#8-klucz-api--plik-env)).
- Wymagana jest licencja na dwie tabele dodatkowe.
- Podczas instalacji dodatku, zostanie dodane do systemu nowe rozwiązanie o nazwie `NCMA_LLMAssistant.Runtime` (`Opcje → Systemowe → Rozwiązania`).

---

## 2. Konfiguracja systemowa

Konfiguracja dostępna w ustawieniach modułu (`Opcje → Nicoma → LLMAssistant`).

| Pole | Typ | Opis |
|---|---|---|
| **Model LLM OpenAI** | lista wyboru (tekst) | Domyślny model LLM używany do zapytań. Dostępne modele: `gpt-4o`, `gpt-4o-mini`, `o1`, `o1-pro`, `o4-mini`, `o3`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-4.1-nano`, `chatgpt-4o-latest`, lista jest jedynie listą podpowiedzi, będzie aktualizowana w kolejnych wersjach. Można uzupełnić pole wartością nie wymienioną na liście. |
| **Bearer OpenAI, domyślny projekt** | tekst (string) | Domyślny Bearer Token dla projektów OpenAI. Stosowany gdy prompt nie ma własnego tokenu. |
| **Licznik retry** | liczba całkowita (int) | Liczba automatycznych ponowień w razie błędu komunikacji z API. Domyślnie: `0`. Brane pod uwagę przy transferze plików do VectorStore |
| **Logowanie debug** | checkbox (bool) | Włącza szczegółowe logowanie żądań i odpowiedzi. Zalecane tylko w środowisku deweloperskim. Zmiana ustawienia wymaga restartu całej aplikacji. |
| **Testy widoczne** | checkbox (bool) | Udostępnia akcje testowe w interfejsie użytkownika. Tylko dla deweloperów. |

---

## 3. Lista Promptów (NCMA_Prompty)

Lista promptów to centralne miejsce konfiguracji wszystkich scenariuszy komunikacji z OpenAI. Każdy rekord opisuje jeden prompt przypisany do konkretnej klasy obiektów biznesowych enova365.

Dostęp: `LLM Assistant → Prompty`

### 3.1 Typy pól tabeli NCMA_Prompt

| Pole | Typ danych | Wymagane | Opis |
|---|---|---|---|
| **Nazwa** | `string` (50 znaków) | ✅ TAK | Unikalna nazwa prompta - klucz główny. Używana do identyfikacji w systemie. |
| **Klasa** | `string` (16 znaków) | NIE | Nazwa tabeli enova365 (TableName), do której prompt jest przypisany, np. `Kontrahenci`, `DokHandlowe`, `Pracownicy`. Decyduje, na jakich obiektach prompt będzie widoczny. |
| **Typ** | `PromptType` (enum) | NIE | Typ prompta określający strategię wywołania. Patrz [tabela typów](#32-typy-promptów-prompttype). |
| **PromptSystem** | `text` | NIE | Kontekst - rola `system` w API OpenAI. Opisuje zachowanie modelu, jego rolę i styl odpowiedzi. **Przesyłane przy typie `Prompt/Completion`** |
| **PromptUser** | `text` | NIE | Prompt użytkownika - rola `user` w API OpenAI. Najczęściej zawiera dane z obiektu biznesowego przekazane dynamicznie przez algorytm C# z sekcji `Code`. |
| **PromptFunction** | `text` | NIE | Definicja Function Calling w formacie JSON. Umożliwia sterowane wywoływanie funkcji przez model. **Nie jest obecnie przesyłane do API** |
| **Code** | `text` | NIE | Kod C# wykonywany w runtime - logika pobierania danych i przetwarzania odpowiedzi. Szczegółowo opisany w [sekcji 3.3](#33-sekcja-code--algorytm-w-c). |
| **Opis** | `text` | NIE | Opis działania prompta dla administratora/dewelopera. Nie jest przesyłany do API. Jest prezentowany przez czynnośc uruchamiającą prompt. |
| **IDAsystenta** | `string` (255 znaków) | NIE | Identyfikator asystenta, prompta, projektu OpenAI w formacie wymagany przy Asystencie, projekcie i prompcie ResponseAPI |
| **Model** | `string` (20 znaków) | NIE | Nadpisanie modelu LLM dla konkretnego prompta (np. `gpt-5.5`). Jeśli puste - używany jest model z konfiguracji globalnej. |
| **Bearer Token** | `string` (255 znaków) | NIE | Bearer Token projektu OpenAI dla tego prompta. Nadpisuje token domyślny z konfiguracji. |
| **Projekt** | `NCMA_Prompt` (relacja) | NIE | Powiązanie z promptem typu `Projekt`. Umożliwia grupowanie promptów w ramach jednego projektu OpenAI. |
| **Asystent** | `NCMA_Prompt` (relacja) | NIE | Powiązanie z promptem typu `Asystent`. Alternatywna metoda wskazania asystenta zamiast podawania ID tekstowego. |
| **Nazwa wyświetlana** | `string` (50 znaków) | NIE | Nazwa widoczna w przyciskach i menu interfejsu użytkownika. Jeśli pusta - używana jest pole `Nazwa`. |
| **Ikona** | `string` (30 znaków) | NIE | Nazwa ikony wyświetlanej przy przycisku akcji w interfejsie enova365. |
| **Asynchroniczny** | `boolean` | NIE | Jeśli zaznaczone - prompt działa w trybie asynchronicznym (Response API). Patrz [rozdział 5](#5-tryb-synchroniczny-i-asynchroniczny--response-api). |
| **Blokada** | `boolean` | NIE | Blokuje prompt przed edycją przez użytkownika. Stosowane dla promptów produkcyjnych. |
| **NaTabeli** | `boolean` | NIE | Jeśli zaznaczone - akcja prompta dostępna będzie działać na zaznaczonych obiektach - jedno wywołanie, PromptUser zostanie wykalkulowany dla wszystkich zaznaczonych obiektów. Jeśli niezaznaczone - jedno wywołanie prompta - jeden obiekt. |

---

### 3.2 Typy promptów (PromptType)

| Wartość | Nazwa wyświetlana | Opis |
|---|---|---|
| `0` - **Completion** | Prompt | Standardowe zapytanie do Chat Completions API. Wysyła `PromptSystem` + `PromptUser` i zwraca odpowiedź tekstową. Najprostszy tryb użycia. |
| `1` - **Assistant** | Asystent | Używa OpenAI Assistants API. Wymaga podania `ID Asystenta` (`asst_xxx`) lub wskazania powiązanego rekordu asystenta. Obsługuje wątki konwersacji (`ThreadID` przechowywany w cechach obiektu). Asystenci są wygaszani aktualnie przez OpenAPI - nie zaleca się użycia. |
| `2` - **Project** | Projekt | Rekord organizacyjny - opisuje projekt OpenAI. **Nie wykonuje żadnej akcji AI.** Służy wyłącznie do grupowania promptów i zarządzania Bearer Tokenami. |
| `4` - **VectorStore** | VectorStore | Umożliwia przeszukiwanie Vector Store OpenAI. Stosowane w scenariuszach RAG (Retrieval Augmented Generation). |
| `8` - **ResponseAPI** | Response API | Używa Responses API (nowe API OpenAI). Obsługuje tryb synchroniczny i **asynchroniczny**. Wymaga podania `IDResponsePrompt`. |

> ⚠️ Tylko typy `Completion`, `VectorStore` i `ResponseAPI` są widoczne jako dostępne akcje na obiektach biznesowych.

---

### 3.3 Sekcja Code - algorytm w C#

Sekcja **Algorytm w C#** (pole `Code`) jest kluczowym elementem każdego prompta. Zawiera kod C# wykonywany dynamicznie w runtime enova365, który:

1. **Pobiera dane** z obiektu biznesowego i buduje treść `PromptUser`.
2. **Przetwarza odpowiedź** modelu i zapisuje wynik z powrotem do systemu.

#### Jak działa sekcja Code?

Generowana jest klasa kalkulatora. Klasa ta jest instancjonowana w runtime, a system automatycznie wstrzykuje do niej właściwości kontekstu:

| Właściwość | Typ | Opis |
|---|---|---|
| `Row` | `Row` | Bieżący rekord obiektu biznesowego, na którym wywołano akcję. |
| `Prompt` | `NCMA_Prompt` | Rekord prompta z definicją (dostęp do treści, modelu itp.). |
| `Session` | `Session` | Sesja enova365 - dostęp do modułów, danych, transakcji. |
| `Module` | `NCMA_LLMAModule` | Moduł LLMAssistant - dostęp do słownika promptów i dziennika zapytań. |
| `Response` | `object` | Po zakończeniu wywołania API - surowa odpowiedź modelu (tekst lub `responseId` w trybie async w metodzie `PrevAction`). |

#### Metody wirtualne do nadpisania

Klasa kalkulatora udostępnia następujące metody, które można nadpisać w algorytmie:

| Metoda | Zwraca | Opis |
|---|---|---|
| `GetSystemPrompt()` | `string` | Dynamicznie buduje treść systemową. Domyślnie zwraca `Prompt.PromptSystem`. |
| `GetUserPrompt()` | `string` | **Najważniejsza metoda** - buduje treść zapytania użytkownika. Pobiera dane z `Row` i zwraca gotowy tekst do wysłania do API. |
| `GetFunctionPrompt()` | `string` | Dynamicznie buduje definicję Function Calling. **nie przesyłane obecnie do API** |
| `GetThreadID()` | `string` | Zwraca ID wątku konwersacji (dla asystentów OpenAI). |
| `GetFileName()` | `string` | Zwraca nazwę pliku przy uploadsie. Domyślnie: `data.json`. |
| `GetImportantObject()` | `object[]` | Zwraca tablicę obiektów do przesłania: `Stream` (pliki PDF) lub `List<(string mimeType, string base64Data)>` (obrazy). Lista załączników do trybu multimodalnego w ResponseAPI obsługuje załączniki obiektu lub inne przekazane jako stream lub base64 (obrazy) |
| `Action()` | `object` | **Wywoływana po otrzymaniu odpowiedzi.** Przetwarza `Response` i zapisuje wyniki do systemu (np. uzupełnia pola dokumentu). |
| `PrevAction()` | `object` | Wywoływana zamiast `Action()` w **trybie asynchronicznym** - przed otrzymaniem odpowiedzi. Może np. wyświetlić komunikat o wysłaniu zapytania. |

#### Przykładowy algorytm (szablon)

```csharp

        // Pobieramy typowany rekord z kontekstu
        private Kontrahent Kontrahent => Row as Kontrahent;

        // Budujemy treść zapytania na podstawie danych z rekordu
        public override string GetUserPrompt()
        {
            return $"Przeanalizuj kontrahenta: {Kontrahent.Nazwa}, NIP: {Kontrahent.NIP}, " +
                   $"adres: {Kontrahent.Adres}. Zaproponuj kategorię ryzyka.";
        }

        // Przetwarzamy odpowiedź i zapisujemy do systemu
        public override object Action()
        {
            var odpowiedz = Response?.ToString();
            
            using (var trans = Session.Logout(true))
            {
                Kontrahent.Opis = odpowiedz;
                trans.Commit();
            }
            
            return odpowiedz; // Wyświetlone użytkownikowi jako komunikat
        }
```

#### Pomocnicze metody statyczne

- **`Core.ListPublicProperties(object obj)`** - zwraca string z listą wszystkich publicznych właściwości obiektu. Przydatne do debugowania i budowania promptów.
- **`BaseCalculator.ExtractAttachments(GuidedRow row)`** - automatycznie wyciąga załączniki z rekordu:
  - Pliki obrazkowe (jpg, jpeg, png) → `List<(string mimeType, string base64Data)>` (gotowe do wysłania jako obrazy w API).
  - Pozostałe pliki (np. PDF) → `Stream` (gotowe do uploadu jako pliki).

#### Dostęp do konfiguracji z kodu

```csharp
// Dostęp do konfiguracji modułu
var config = Session.NCMA_Config();
string model = config.ModelOpenAI;
string bearer = config.BearerDefault;
```

---

## 4. Dziennik zapytań (NCMA_LLMARequest)

Każde wywołanie API w trybie asynchronicznym jest rejestrowane w tabeli dziennika. Dziennik jest również przewidziany do przetwarzania wsadowego, które zostanie zaimplementowane w przyszłości.

Dostęp: `Konfiguracja → Nicoma LLM Assistant → Zapytania AI`

### 4.1 Typy pól tabeli NCMA_LLMARequest

| Pole | Typ danych | Opis |
|---|---|---|
| **Utworzono** | `datetime` | Data i godzina utworzenia zapytania. Klucz sortowania. |
| **ReqTyp** | `RequestType` (enum) | `Request` - pojedyncze wywołanie; `Batch` - wywołanie wsadowe. |
| **ReqStatus** | `RequestStatus` (enum) | Aktualny stan przetwarzania. Patrz [tabela statusów](#42-statusy-zapytań-requeststatus). |
| **Model** | `string` (64 znaki) | Model LLM użyty do wywołania. |
| **Prompt** | `NCMA_Prompt` (relacja) | Powiązanie z definicją prompta, który wygenerował to wywołanie. |
| **Row** | `IGuidedRow` | Powiązanie z obiektem biznesowym (dokumentem, kontrahentem itp.), z którego pochodzi wywołanie. |
| **RequestPayload** | `text` | Surowa treść JSON wysłana do OpenAI API. |
| **ResponsePayload** | `text` | Surowa treść JSON odpowiedzi zwróconej przez API. |
| **Info** | `text` | Dodatkowe informacje techniczne. W trybie async przechowuje `responseId` zwrócone przez API (`resp_xxx`). |
| **ResponseStatusCode** | `string` (20 znaków) | Kod statusu HTTP lub specyficzny dla dostawcy (np. `200`, `429`, `500`). |
| **Zakonczono** | `datetime` | Czas zakończenia przetwarzania. Wypełniany po sukcesie w trybie async. |

### 4.2 Statusy zapytań (RequestStatus)

| Wartość | Opis |
|---|---|
| `0` - **Pending** | Zapytanie oczekuje na przetworzenie lub odpowiedź (tryb async - jeszcze niegotowe). |
| `1` - **Sent** | Zapytanie zostało wysłane do API; oczekiwanie na odpowiedź (tryb async). |
| `2` - **Success** | Odpowiedź odebrana i przetworzona pomyślnie. |
| `3` - **Failed** | Wywołanie zakończyło się błędem. |
| `4` - **Cancelled** | Wywołanie zostało anulowane. |

---

## 5. Tryb synchroniczny i asynchroniczny - Response API

Tryb działania dotyczy promptów typu **ResponseAPI** (`Typ = 8`). Wybór trybu następuje przez pole **Asynchroniczny** na definicji prompta.

### 5.1 Tryb synchroniczny

**Warunek:** `Typ = ResponseAPI` i `Asynchroniczny = false`

```
Użytkownik klikа „Przetwórz z AI"
        ↓
System instancjonuje klasę z sekcji Code
        ↓
Wywołuje GetUserPrompt() → buduje treść zapytania
        ↓
Wysyła do Responses API (ProcessMessageByResponseAPI)
        ↓  [blokuje UI - pasek postępu]
Odbiera odpowiedź (OutputText)
        ↓
Ustawia Response = odpowiedź tekstowa
        ↓
Wywołuje Action() → zapis do systemu → zwraca obiekt
        ↓
Zwraca wynik do użytkownika
```

**Charakterystyka:**
- Użytkownik czeka na odpowiedź z zablokowanym interfejsem.
- Wynik zapisywany jest natychmiast w metodzie `Action()`.
- Stosowany dla krótkich zapytań.
- `Response` w metodzie `Action()` zawiera **pełny tekst odpowiedzi** modelu.

---

### 5.2 Tryb asynchroniczny

**Warunek:** `Typ = ResponseAPI` i `Asynchroniczny = true`

Tryb asynchroniczny dzieli przepływ na **dwa osobne kroki**:

#### Krok 1 - Wysłanie zapytania (akcja „Asystent LLM")

```
Użytkownik klikа „Asystent LLM"
        ↓
System instancjonuje klasę z sekcji Code
        ↓
Wywołuje GetUserPrompt() → buduje treść zapytania
        ↓
Wysyła do Responses API (StartResponseRequest)
        ↓  [NIE czeka na odpowiedź modelu]
Odbiera responseId (np. resp_abc123)
        ↓
Tworzy rekord NCMA_LLMARequest ze statusem „Sent"
        ↓  (responseId zapisany w polu Info)
Ustawia Response = responseId
        ↓
Wywołuje PrevAction() → opcjonalny komunikat dla użytkownika
        ↓
Kończy akcję - UI odblokowany
```

#### Krok 2 - Pobranie odpowiedzi (akcja „Pobierz odpowiedź")

```
Użytkownik klikа „Pobierz odpowiedź"
        ↓
System wyszukuje rekord NCMA_LLMARequest powiązany
z bieżącym rekordem i promptem
        ↓
Odpytuje API o status (CheckResponseStatus) na podstawie responseId
        ↓
[Jeśli niegotowe] → aktualizuje status na Pending
                   → zwraca komunikat „Odpowiedź nie jest jeszcze gotowa"
        ↓
[Jeśli gotowe]    → aktualizuje NCMA_LLMARequest: Status=Success,
                    ResponsePayload, Zakończono
                   → ustawia Response = pełny tekst odpowiedzi
                   → wywołuje Action() → zapis do systemu
```

**Charakterystyka:**
- Użytkownik może zamknąć dokument i wrócić do niego później.
- Idealny dla modeli "myslących" i innych z dłuższym czasem odpowiedzi.
- `PrevAction()` - wywoływana po wysłaniu (brak odpowiedzi, `Response` = `responseId`).
- `Action()` - wywoływana po pobraniu gotowej odpowiedzi (`Response` = tekst).
- Historia zapytań widoczna w dzienniku `NCMA_LLMARequest`.

#### Porównanie trybów

| Cecha | Synchroniczny | Asynchroniczny |
|---|---|---|
| Pole „Asynchroniczny" | ❌ `false` | ✅ `true` |
| Blokuje UI | Tak | Nie |
| Kiedy wywoływana `Action()` | Natychmiast po odpowiedzi | Przy „Pobierz odpowiedź", lub z wykorzystaniem HZ |
| Kiedy wywoływana `PrevAction()` | Nigdy | Po wysłaniu (przed odpowiedzią) |
| Wartość `Response` w `Action()` | Tekst odpowiedzi | Tekst odpowiedzi |
| Wartość `Response` w `PrevAction()` | N/A | `responseId` (np. `resp_abc123`) |
| Rekord w dzienniku | Nie (opcjonalnie) | Tak - zawsze tworzony |
| Zastosowanie | Krótkie zapytania | Długie / zasobochłonne zapytania, przetwarzanie poza godzinami pracy |

---

## 6. Obsługa asystentów OpenAI

Prompty typu **Assistant** używają OpenAI Assistants API z obsługą wątków konwersacyjnych.

- **ThreadID** - identyfikator wątku jest automatycznie zapisywany w cechach obiektu biznesowego (`Cecha ThreadID`). Dzięki temu kolejne wywołania na tym samym rekordzie kontynuują tę samą rozmowę.
- Akcja **„Wyczyść ThreadID"** (`NCMA_WyczyscThreadIDWorker`) usuwa zapisany ID wątku i wymusza rozpoczęcie nowej konwersacji.
- Akcja **„Załóż cechę ThreadID na tabeli"** (`NCMA_ZalozCecheThreadIDNaTabeliWorker`) zakłada niezbędną cechę na wybranej tabeli enova365.
> ⚠️ Tryb Assistant zostanie wycofany w sierpniu 2026

---

## 7. Akcje dostępne dla użytkownika

Na każdym obiekcie biznesowym, do którego przypisany jest aktywny prompt, dostępne są następujące akcje w menu **Nicoma AI**:

| Akcja | Widoczność | Opis |
|---|---|---|
| **Przetwórz z AI** | Na formularzu | Wykonuje prompt synchronicznie na bieżącym rekordzie. |
| **Asystent LLM** | Na liście (tabeli) | Wykonuje prompt na zaznaczonym rekordzie (lub wielu rekordach dla trybu tabelarycznego). |
| **Pobierz odpowiedź** | Na liście (tabeli) | Pobiera gotową odpowiedź dla uprzednio wysłanego zapytania asynchronicznego. |

> Akcje są widoczne wyłącznie gdy:
> - Do obiektu przypisany jest co najmniej jeden aktywny (niezablokowany) prompt.
> - Użytkownik posiada aktywną licencję modułu.

---

## 8. Klucz API - plik .env

Klucz API OpenAI przechowywany jest jako **globalny załącznik** w bazie enova365 w formacie pliku `.env`.

**Nazwa pliku załącznika:**  `openai.env`.

**Format pliku:**

```env
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Klucz jest automatycznie odczytywany przy każdym wywołaniu API. Nie jest przechowywany w konfiguracji widocznej dla użytkowników.
Wgranie takiego pliku nie jest wymagane, klucz może zapisany w konfiguracji lub bespośrednio przy projekcie.


**Jak dodać klucz:**
1. Przejdź do `Narzędzia → Opcje → Ogólne → Załączniki globalne`.
2. Dodaj nowy załącznik o nazwie zgodnej z konfiguracją (np. `openai.env`).
3. Treść pliku: `OPENAI_API_KEY=twój_klucz_api`.

---

## 9. Obsługa załączników i obrazów

W metodzie `GetImportantObject()` można zwrócić pliki i obrazy do przesłania wraz z zapytaniem do API:

```csharp
public override object[] GetImportantObject()
{
    // Automatyczne wyciąganie załączników z rekordu (GuidedRow)
    return ExtractAttachments(Row as GuidedRow);
}
```

Metoda `ExtractAttachments` zwraca odpowiedni Listę ze strumieniami danych, dla plików PDF, a dla obrazów listę z wartościami `(mime, base64)`

**Obsługiwane formaty:**

| Format | Sposób przesłania |
|---|---|
| `.jpg`, `.jpeg` | Obraz base64 (vision) |
| `.png` | Obraz base64 (vision) |
| `.bmp` | Obraz base64 (vision) |
| Pozostałe (np. `.pdf`) | Upload pliku (File API OpenAI) |

---

## 10. Wskazówki i dobre praktyki

1. **Zacznij od pola Opis** - opisz cel prompta zanim zaczniesz pisać algorytm. Ułatwi to późniejsze utrzymanie.
2. **Testuj na środowisku deweloperskim** z włączonym **Logowaniem debug** - surowe payloady żądań i odpowiedzi będą widoczne w dzienniku.
3. **Blokada promptów produkcyjnych** - ustaw `Blokada = true` na gotowych promptach, aby zapobiec przypadkowym zmianom.
4. **Tryb asynchroniczny dla modeli o-series** - modele `o1`, `o3`, `o1-pro` mają dłuższy czas odpowiedzi. Zawsze używaj trybu asynchronicznego.
5. **Jeden prompt = jedna odpowiedzialność** - unikaj łączenia wielu logik w jednym algorytmie. Lepiej stworzyć kilka promptów.
6. **Obsługa błędów w `Action()`** - zawsze sprawdzaj, czy `Response` nie jest pusty przed próbą zapisu do systemu.
7. **Nazwy wyświetlane** - wypełnij pole `Nazwa wyświetlana`, aby przyciski w UI były czytelne dla użytkownika końcowego (zamiast technicznej nazwy prompta).
8. **VectorStore** - stosuj do przeszukiwania dużych baz wiedzy (dokumentacje, FAQ, regulaminy) załadowanych wcześniej do OpenAI Vector Store.