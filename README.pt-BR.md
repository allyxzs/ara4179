# Guia de Pet Idoso · ARA 4179

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4179/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4179/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Pet Idoso logo">

**Guia interativo de pet idoso com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de pet idoso com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Mitos viajam mais rápido que fatos: confira qualquer dica com o veterinário ou uma fonte confiável de saúde animal antes de testar.
- Mudanças da idade merecem check-ups veterinários regulares: apetite, peso, mobilidade ou comportamento diferentes num pet idoso são motivo para agendar consulta, não esperar.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, nunca falha de cuidado.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu pet ou você é enviado a lugar nenhum.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:41790> — inglês padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Tópicos do guia** = `14.0`
- **Tópicos lidos** = `8.0`
- **Tópicos por semana** = `2.0`
- **Semanas de leitura** = `6.0`

Saídas:

- **Tópicos restantes**: `6.0`
- **Necessário por semana**: `1.0`
- **Projeção de tópicos lidos**: `14.0`
- **Lido até aqui (%)**: `57.14`

```console
$ ./bin/ara4179 demo
Senior Pet Care Guide
{"agent": "ara4179", "name": "Senior Pet Care Guide", "inputs": [14.0, 8.0, 2.0, 6.0], "result": [6.0, 1.0, 14.0, 57.14]}
$ ./bin/ara4179 calculate 14.0 8.0 2.0 6.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4179","port":41790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (inglês padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os testes prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Dados do seu pet e seus nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: não substitui o veterinário e não dá diagnóstico nem tratamento. Decisões de saúde são com o veterinário; numa emergência, procure atendimento veterinário imediatamente. Mudanças da idade merecem check-ups veterinários regulares: apetite, peso, mobilidade ou comportamento diferentes num pet idoso são motivo para agendar consulta, não esperar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (conta central com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (41xx · Pets, Animais Domésticos & Cuidado Animal).
