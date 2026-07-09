# CFO — Dashboard Infolink

Dashboard consolidado (Map Marker Coleta) com atualização automática
via GitHub Actions, integrando futuramente com a API do Voalle.

## Estrutura

```
CFO/
├── .github/
│   └── workflows/
│       └── atualizar-dashboard.yml   → workflow que roda a cada hora
├── scripts/
│   └── buscar_dados.py               → busca dados na API do Voalle
├── data/
│   └── dados.json                    → dados atualizados automaticamente
└── index.html                        → dashboard (abre na raiz do GitHub Pages)
```

## Como colocar no ar

1. Crie um repositório no GitHub chamado `CFO` (público ou **privado**,
   recomendado privado por conter dados de clientes/rede).
2. Faça upload de todos os arquivos desta pasta mantendo a estrutura
   (a pasta `.github` precisa estar na raiz do repositório).
3. Vá em **Settings → Pages** e ative o GitHub Pages na branch `main`.
   O dashboard ficará em algo como:
   `https://SEU-USUARIO.github.io/CFO/`
4. Quando tiver as credenciais da API do Voalle:
   - Vá em **Settings → Secrets and variables → Actions**
   - Adicione `VOALLE_CLIENT_ID` e `VOALLE_CLIENT_SECRET`
   - Edite `scripts/buscar_dados.py` com as URLs reais da API
     (autenticação e endpoint de dados), conforme a documentação
     fornecida pelo Voalle/TI da Infolink.
5. O workflow em `.github/workflows/atualizar-dashboard.yml` passará
   a rodar automaticamente a cada hora, atualizando `data/dados.json`
   e fazendo commit sozinho — sem necessidade de acessar o GitHub
   manualmente.

## Status atual

- ✅ Dashboard estático (`index.html`) pronto para publicar
- ⏳ Integração com API do Voalle pendente de credenciais/documentação
- ⏳ `data/dados.json` ainda não é consumido pelo `index.html` — isso
  será conectado assim que a API estiver configurada
