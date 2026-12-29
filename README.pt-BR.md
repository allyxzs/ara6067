# Organizador de Escolas e Cursos do Bairro · ARA 6067

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6067/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6067/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Escolas e Cursos do Bairro logo">

**Registro de matrículas e prazos escolares.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Registro de matrículas e prazos escolares. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Documentos, comprovante de endereço, carteira de vacinação: liste cada prazo de matrícula com os papéis exigidos para nada aparecer no último dia.
- Regras e datas são de cada escola e rede de ensino: confirme o calendário oficial antes de confiar no seu registro.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Print da tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60670> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Matrículas e prazos escolares a acompanhar** = `30.0`
- **Já confirmados** = `9.0`
- **Prazos resolvidos por semana** = `2.0`
- **Semanas até o fim das matrículas** = `7.0`

Saídas:

- **Prazos ainda abertos**: `21.0`
- **Necessário por semana**: `3.0`
- **Projeção de confirmados**: `23.0`
- **Progresso das matrículas (%)**: `30.0`

```console
$ ./bin/ara6067 demo
Neighborhood Schools & Courses Organizer
{"agent": "ara6067", "name": "Neighborhood Schools & Courses Organizer", "inputs": [30.0, 9.0, 2.0, 7.0], "result": [21.0, 3.0, 23.0, 30.0]}
$ ./bin/ara6067 calculate 30.0 9.0 2.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6067","port":60670}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Confirme horários, regras de matrícula e detalhes de transporte com a própria escola. Regras e datas são de cada escola e rede de ensino: confirme o calendário oficial antes de confiar no seu registro.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
