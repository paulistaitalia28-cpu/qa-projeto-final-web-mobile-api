# 🛴 Projeto Final — Testes Web, Mobile e API (Urban Scooter)

Projeto final do bootcamp: teste completo do **Urban Scooter**, um serviço de aluguel de patinetes, cobrindo **Web**, **Mobile** e **API**.

> *"Uma entrega incrível... um projeto de altíssima qualidade, com uma cobertura que demonstra muita criatividade, maturidade e atenção aos detalhes."*
> — Laura Siqueira Saporski, revisora TripleTen

## 🎯 Objetivo
Aplicar técnicas de design de teste em um produto real, documentar casos de teste nas três camadas e registrar os defeitos encontrados.

## 🌐 Web — Formulário de pedido
- **77 casos de teste** usando **classes de equivalência** e **análise de valor limite (BVA)**
- Campos cobertos: **Nome, Sobrenome, Endereço, Estação de metrô, Telefone, Data de entrega, Período de locação, Cor e Comentário**
- Cenários de caracteres inválidos, campos vazios, limites mínimo/máximo, datas passadas e futuras, colar texto (Ctrl+V)
- Execução em **dois navegadores**: Chrome 1280×720 e Opera 1280×720

| Resultado (execuções nos dois navegadores) | Quantidade |
|---|---|
| ✅ Aprovados | 136 |
| ❌ Reprovados | 18 |

## 🔌 API — Courier
| Método | Endpoint | Casos |
|---|---|---|
| POST | `/api/v1/courier` | 19 — criação com dados válidos, limites de login/senha/nome e campos ausentes |
| DELETE | `/api/v1/courier/:id` | 7 — exclusão com ID válido, inexistente, negativo, decimal e não numérico |

| Resultado | Quantidade |
|---|---|
| Casos de teste de API | **26** |
| ✅ Aprovados | 14 |
| ❌ Reprovados | 12 |

### 🐞 Principal defeito de API
A API **aceita a criação de courier com dados inválidos** (login, senha ou nome fora dos limites, campos ausentes) e retorna **201 Created**, quando deveria retornar **400 Bad Request** ou **409 Conflict**.

## 📱 Mobile
O teste mobile foi **bloqueado**: ao fazer login, o aplicativo **Urban Scooter apresenta crash** após alguns minutos de uso. O problema foi **reportado à equipe da TripleTen**.

## 🛠️ Ferramentas
Google Chrome · Opera · Chrome DevTools · Postman · Android Studio · Jira · Google Sheets

## 📚 O que aprendi
- Aplicar classes de equivalência e BVA campo a campo em um formulário real
- Testar a mesma funcionalidade em navegadores diferentes
- Validar APIs (POST/DELETE) com cenários positivos e negativos
- Reportar um bloqueio de ambiente (crash) de forma clara

## 🚀 Melhorias possíveis
- Concluir os testes mobile quando o ambiente estiver estável
- Anexar os prints dos bugs registrados no Jira
- Automatizar os testes do formulário web com Selenium + Pytest

## 📂 Arquivos
| Arquivo | Descrição |
|---|---|
| [1-casos-de-teste-web.csv](./casos-de-teste/1-casos-de-teste-web.csv) | 77 casos de teste Web |
| [2-casos-de-teste-mobile.csv](./casos-de-teste/2-casos-de-teste-mobile.csv) | Teste mobile (bloqueado por crash) |
| [3-casos-de-teste-api.csv](./casos-de-teste/3-casos-de-teste-api.csv) | 26 casos de teste de API |
| [planilha-casos-de-teste.pdf](./casos-de-teste/planilha-casos-de-teste.pdf) | Planilha completa em PDF |
| [planilha-casos-de-teste.xlsx](./casos-de-teste/planilha-casos-de-teste.xlsx) | Planilha original (Excel) |

## 👩‍💻 Autora

**Fernanda Gomes da Silva** — Analista de QA Júnior · Alba Adriatica, Itália
[LinkedIn](https://www.linkedin.com/in/fernanda-gomes-a1aa92296) · [GitHub](https://github.com/paulistaitalia28-cpu) · [Portfólio completo](https://github.com/paulistaitalia28-cpu/QA-Portfolio)

> Projeto desenvolvido no **Bootcamp de Analista de QA da TripleTen** (330h, 2026).
