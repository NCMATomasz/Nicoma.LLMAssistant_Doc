# NCMA_LLMAListener

Plik `defSchedulera_NCMA_LLMAssistant.xml` definiuje zadanie Harmonogramu Zadań o nazwie `NCMA_LLMAListener`.

## Co robi kod akcji automatycznej

Akcję realizuje metoda `NCMA_ProcessRequests()` oznaczoną atrybutem `NCMA, Sprawdź odpowiedzi`.

Metoda:

- pobiera z modułu `NCMA_LLMA` listę rekordów `NCMA_LLMARequest`,
- filtruje tylko zgłoszenia o statusie `Sent` lub `Pending`,
- dla każdego takiego rekordu sprawdza, czy istnieje powiązany `Row` oraz `Prompt`,
- otwiera nową sesję, pobiera odpowiednie obiekty w tej sesji i wywołuje metodę pobrania odpowiedzi `NCMA_PromptExecuteBase.BaseExecuterGetResponseAction(rowSes, reqSes.Prompt)`,
- zapisuje zmiany w sesji.

Jeżeli podczas przetwarzania danego zgłoszenia wystąpi błąd, rekord jest oznaczany jako:

- `ReqStatus = Failed`,
- `ResponseStatusCode = LISTENER_ERROR`,
- `Zakonczono = DateTime.Now`.

W praktyce zadanie pełni rolę listenera, który cyklicznie sprawdza, czy dla wcześniej wysłanych zapytań z LLMAssistant wróciła już odpowiedź i czy można ją przetworzyć.

## Zalecana konfiguracja

To zadanie jest przeznaczone do pracy jako wtyczka Harmonogramu zadań. Zalecamy ustawić jego uruchamianie **co minutę**, aby możliwie szybko odbierało i przetwarzało odpowiedzi bez większego opóźnienia.
