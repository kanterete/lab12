# PAwChO – Laboratorium 12


## Utworzenie sieci mostkowej

Utworzono sieć mostkową definiowaną przez użytkownika o nazwie `lab12net`.

```
docker network create --driver bridge lab12net
```

Wynik:

<img width="525" height="54" alt="brave_kgHDYiSO0A" src="https://github.com/user-attachments/assets/84f7b4a7-1b26-4bcf-a040-1a7fa9f2b21c" />

Sprawdzenie listy sieci:

```
docker network ls
```

Wynik:

<img width="319" height="119" alt="brave_xvNV3WrPV8" src="https://github.com/user-attachments/assets/76861b4b-db1e-4aba-b404-f165626c4002" />

## Uruchomienie kontenerów

Uruchomiono trzy kontenery z obrazu `nginx:latest`. Każdy kontener został podłączony do sieci `lab12net`.

Strona HTML została zamontowana do katalogu `/usr/share/nginx/html` w trybie `read-only`, natomiast osobne katalogi z logami zostały zamontowane do `/var/log/nginx`.

### Kontener web1

```
docker run -d `
  --name web1 `
  --network lab12net `
  -p 8081:80 `
  --mount type=bind,source="$HOME\lab12\html",target=/usr/share/nginx/html,readonly `
  --mount type=bind,source="$HOME\lab12\logs\web1",target=/var/log/nginx `
  nginx:latest
```

Wynik:

<img width="619" height="359" alt="brave_OYOuBz2fu2" src="https://github.com/user-attachments/assets/7662cc43-fa09-4878-8ba4-460bd03cc357" />

### Kontener web2

```
docker run -d `
  --name web2 `
  --network lab12net `
  -p 8082:80 `
  --mount type=bind,source="$HOME\lab12\html",target=/usr/share/nginx/html,readonly `
  --mount type=bind,source="$HOME\lab12\logs\web2",target=/var/log/nginx `
  nginx:latest
```

Wynik:

<img width="625" height="142" alt="brave_5NG57Iq2ee" src="https://github.com/user-attachments/assets/3b4b87a1-18a6-4e01-b981-f4925cb5d083" />

### Kontener web3

```
docker run -d `
  --name web3 `
  --network lab12net `
  -p 8083:80 `
  --mount type=bind,source="$HOME\lab12\html",target=/usr/share/nginx/html,readonly `
  --mount type=bind,source="$HOME\lab12\logs\web3",target=/var/log/nginx `
  nginx:latest
```

Wynik:

<img width="622" height="140" alt="brave_lRiDoC4Zbl" src="https://github.com/user-attachments/assets/cdf6b18d-a92a-41b8-aa80-0a4a001fa62e" />

## Sprawdzenie działania kontenerów

Po uruchomieniu sprawdzono działające kontenery.

```
docker ps
```

Wynik:

<img width="973" height="89" alt="Code_nO8VhlqepS" src="https://github.com/user-attachments/assets/1a5fb74e-9340-4d29-bf75-48f72c9e0ab4" />

Wynik potwierdza, że kontenery `web1`, `web2` i `web3` działają oraz są dostępne z poziomu hosta na portach `8081`, `8082` i `8083`.

## Sprawdzenie podłączenia kontenerów do sieci

Sprawdzono szczegóły sieci `lab12net`.

```
docker network inspect lab12net | jq ".[].Containers"
```

Wynik:

<img width="682" height="427" alt="Code_M1NjKHTeXZ" src="https://github.com/user-attachments/assets/974a45fb-6796-4b57-b7d1-26506befb5e1" />

Wynik potwierdza, że wszystkie trzy kontenery zostały podłączone do jednej sieci mostkowej definiowanej przez użytkownika o nazwie `lab12net`.

## Sprawdzenie dostępności stron z hosta

Sprawdzenie serwerów:

```
curl http://localhost:8081
curl http://localhost:8082
curl http://localhost:8083
```

Wyniki:

<img width="548" height="614" alt="brave_TDcyS1haEi" src="https://github.com/user-attachments/assets/3ed74f1a-ee23-41b4-8c54-359d3e6fa3c0" />

Wyniki potwierdzają, że wszystkie trzy serwery poprawnie wyświetlają przygotowaną stronę HTML.

## Sprawdzenie trybu read-only dla strony HTML

Sprawdzono konfigurację montowania wolumenów dla kontenerów

```
docker inspect web1 --format='{{json .Mounts}}'
```

Wynik:

<img width="624" height="88" alt="brave_dzHobwuimE" src="https://github.com/user-attachments/assets/3ed93d8d-0752-4913-95fa-83a8e3cda73c" />

Wynik potwierdza, że katalog ze stroną HTML został zamontowany w trybie tylko do odczytu, ponieważ dla `/usr/share/nginx/html` wartość `RW` wynosi `false`.

## Sprawdzenie zapisu logów

Wygenerowano wpisy w logach przez wejście na każdą stronę, następnie sprawdzono katalogi logów na hoście.

```
dir $HOME\lab12\logs\web1
dir $HOME\lab12\logs\web2
dir $HOME\lab12\logs\web3
```

Wyniki:

<img width="474" height="587" alt="brave_LCs9BD5cJx" src="https://github.com/user-attachments/assets/f8b73e5a-57f8-4d30-a46a-8db94cc19cc6" />

Sprawdzenie zawartości plików `access.log`:

```
type $HOME\lab12\logs\web1\access.log
type $HOME\lab12\logs\web2\access.log
type $HOME\lab12\logs\web3\access.log
```

Wyniki:

<img width="620" height="257" alt="brave_XhhAvWKMA6" src="https://github.com/user-attachments/assets/0fe16305-8549-4e16-94b8-15283305a58f" />

Wyniki potwierdzają, że każdy serwer zapisuje logi do osobnego katalogu znajdującego się na hoście.
