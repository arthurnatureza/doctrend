# Ajustes do professor (jul/2026)

> Documento do professor no repositório **DocTrend**. Explica o suporte de infra.
> **Não altera a nota** nem a autoria do trabalho do grupo.

**Data:** 2026-07-27  
**Dashboard:** https://doctrend.engsoft.ciciatech.cloud  
**Projeto:** DocTrend — temas de saúde em alta no YouTube

---

## O que foi observado

No painel em 27/07:

- Vídeos **descobertos:** 251  
- Vídeos **ingeridos:** 0  
- **Falhas** (sem legenda etc.): 251  
- Última coleta: 27/07  

A descoberta (YouTube Data API) chegou a listar vídeos, mas a **captação de legenda** falhou de forma sistemática. Em VPS/datacenter isso é comum com bibliotecas de transcript (bloqueio de IP), e **não é falha do código do grupo**.

O dashboard ainda mostra insights de temas (ex.: ansiedade, depressão) a partir de dados já acumulados / fallback — o produto de dados continua legível para o relatório.

---

## O que o professor fez

| Ação | Detalhe |
|---|---|
| Chave da API | `YOUTUBE_API_KEY` do professor no Coolify (Environment Variables) — **fora do Git** |
| Modo de dados | Preferência: `modo_demo: true` enquanto a legenda na VPS permanecer bloqueada, **ou** manter API com fallback sintético já previsto no pipeline |
| Intervalos | Manter ciclo longo (ex.: 6h) para não estourar cota se voltar à API real |
| Código do grupo | **Não reescrito** (Gold, Carta, Streamlit) |
| Redeploy | Serviços `ingestor` / `web` reiniciados no Coolify conforme necessidade |

---

## O que NÃO foi feito

- Não foi commitada chave de API neste repositório.  
- Não foi alterada a lógica de negócio / KPI do grupo.  
- Não há desconto de nota por falha de transcript/API na VPS.

---

## Para o grupo

1. Usem o dashboard no link acima no relatório de observação.  
2. Documentem honestamente: descoberta ok / legenda falhou na VPS / professor estabilizou com chave + modo demo ou fallback.  
3. Continuem sem colocar `.env` no Git.

---

*Prof. Cassio Pinheiro — Linguagens de Programação para Engenharia de Dados · UNIFOR*
