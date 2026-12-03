# Calculadora e Matriz DIFAL — Remetentes GO & SP

Aplicação web estática (HTML, CSS e JavaScript puro) para simulação de **DIFAL (Diferencial de Alíquota do ICMS)** e **FCP** em operações interestaduais com remetentes de **Goiás (GO)** e **São Paulo (SP)** destinadas às 27 Unidades Federativas do Brasil.

## Funcionalidades

- **Calculadora Interativa:** Seleção de UF remetente (`GO` ou `SP`), UF destinatária (27 UFs), tipo de destinatário (*Não Contribuinte EC 87/15* ou *Contribuinte Uso/Consumo/Ativo*) e origem da mercadoria (*Nacional* ou *Importada 4% — Resolução SF 13/2012*).
- **Motor de Cálculo Automático:** Identifica automaticamente a aplicação de **Base Única** ou **Base Dupla (Cálculo por Dentro)** conforme a legislação de destino pós-LC 190/2022, exibindo a memória de cálculo passo a passo.
- **Histórico & Exportação:** Registro de múltiplas simulações na sessão com exportação em **CSV** e download da matriz completa em **JSON** ou **CSV**.
- **Documentação Técnica:** Fórmulas aplicadas e esquema DDL SQL (`CREATE TABLE`) pronto para integração em backend.

## Estrutura do Repositório

```text
calculadora-difal-go-sp/
├── .github/
│   └── workflows/
│       └── deploy-pages.yml   # Deploy automático no GitHub Pages
├── data/
│   └── matriz_difal_uf.json   # Base estruturada das 27 UFs para consumo via API/scripts
├── index.html                 # Aplicação web completa (standalone)
├── .gitignore                 # Arquivos ignorados pelo Git
└── README.md                  # Documentação do projeto
```

## Como Publicar no GitHub Pages

1. Crie um novo repositório no GitHub (ex.: `calculadora-difal-go-sp`).
2. Extraia os arquivos deste pacote e envie para a branch `main`:
   ```bash
   git init
   git add .
   git commit -m "feat: estrutura inicial da calculadora e matriz DIFAL GO e SP"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/calculadora-difal-go-sp.git
   git push -u origin main
   ```
3. No GitHub, acesse **Settings > Pages**, selecione **GitHub Actions** (ou **Deploy from a branch** -> `main` / `/root`) e aguarde a publicação.
