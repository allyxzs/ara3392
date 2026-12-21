# Códigos e cifras · Construtor visual · ARA 3392

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Constrói códigos de letras visualmente: perímetro, área, cópias e diagonal em qualquer escala.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Constrói códigos de letras visualmente: perímetro, área, cópias e diagonal em qualquer escala. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Dobrar o lado quadruplica a área — escale com respeito.
- Perímetro cresce em linha, área cresce em quadrado.
- A margem cobre corte, espaçamento e um erro honesto.
- Desenhe uma vez no papel quadriculado; o olho aprende mais rápido que a fórmula.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33920> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Lado / raio** = `13.0`
- **Cópias a construir** = `4.0`
- **Escala (%)** = `100.0`
- **Margem (%)** = `10.0`

Saídas:

- **Perímetro (um)**: `52.0`
- **Área (um)**: `169.0`
- **Área total com margem**: `743.6`
- **Diagonal**: `18.38`

```console
$ ./bin/ara3392 demo
Codes & Ciphers Visual Builder
{"agent": "ara3392", "name": "Codes & Ciphers Visual Builder", "inputs": [13.0, 4.0, 100.0, 10.0], "result": [52.0, 169.0, 743.6, 18.38]}
$ ./bin/ara3392 calculate 13.0 4.0 100.0 10.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3392","port":33920}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
