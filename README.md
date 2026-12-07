# RPA de Envio de Notas Fiscais (Python + Playwright)

Automação que decide **quais notas fiscais estão prontas para envio** e um **robô que faz o upload** num portal web, com login em duas etapas, controle de duplicidade e confirmação do envio.

> **Dados e portal 100% fictícios.** O repositório inclui um portal de teste próprio (`portal_teste/`) para o robô ter onde rodar. Nenhum sistema, dado ou código de empresa real foi utilizado.

## O problema

Uma operação precisa enviar todo mês as notas fiscais de dezenas de lojas para um portal. O processo manual é lento e tem armadilhas:

- é preciso descobrir **qual PDF corresponde a qual loja**, e lojas do mesmo grupo podem ter **o mesmo CNPJ**;
- algumas lojas **não faturaram** no mês e não têm nota;
- a planilha de controle pode ter **CNPJ digitado errado**;
- o portal pede um **código de verificação por e-mail** no login;
- depois de salvar, o portal **não mostra mensagem de sucesso**. A única forma de confirmar o envio é olhar a listagem.

## Solução em duas etapas

### 1. Manifesto (`src/montar_manifesto.py`)

Cruza a planilha de controle com a exportação da prefeitura usando **CNPJ + valor** e classifica cada loja e mês:

| Status | Significado |
|---|---|
| `pronto` | Nota encontrada e PDF disponível |
| `sem_valor` | Loja sem faturamento no mês (não é erro) |
| `cnpj_invalido` | O CNPJ da planilha falha na validação dos dígitos verificadores |
| `aguardando_nf` | Nota ainda não emitida |
| `sem_pdf` | Nota existe, mas o arquivo não foi encontrado |

### 2. Robô (`src/robo_envio.py`)

1. Faz login e lê o código de verificação na "caixa de e-mail".
2. Lê o painel para saber o que **já foi enviado** e **não envia de novo** (idempotência).
3. Para cada nota `pronto`: seleciona a loja, preenche o período, anexa o PDF e salva.
4. **Confere no painel** se o envio apareceu e grava tudo em `output/log_envio.csv`.
5. Um erro numa nota não derruba o lote inteiro.

## Como rodar

```bash
pip install -r requirements.txt
playwright install chromium

python src/gerar_dados.py
python src/montar_manifesto.py

# terminal 1: sobe o portal de teste
python portal_teste/app.py

# terminal 2: roda o robô (credenciais do portal de TESTE, via variáveis de ambiente)
set PORTAL_USUARIO=robo@exemplo.com        # no Linux/Mac: export PORTAL_USUARIO=...
set PORTAL_SENHA=senha-de-teste
python src/robo_envio.py --dry-run          # mostra o que faria
python src/robo_envio.py --ver              # executa mostrando o navegador
```

Rode o robô duas vezes: na segunda, todas as notas aparecem como `ignorado_ja_existia`.

## Decisões técnicas

- **Credenciais fora do código:** usuário e senha vêm de variáveis de ambiente, nunca ficam no repositório.
- **Validação de CNPJ pelos dígitos verificadores:** erro de digitação é barrado antes de virar envio errado.
- **CNPJ + valor como chave:** resolve o caso de lojas que compartilham CNPJ.
- **Idempotência:** rodar o robô duas vezes não gera envio duplicado.
- **Confirmação ativa:** como o sistema não confirma o sucesso, o robô verifica o resultado por conta própria.

## Tecnologias

Python · Playwright · pandas · Flask (portal de teste)
