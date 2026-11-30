# Agente de RH com RAG e Reranking

Assistente que responde dúvidas dos colaboradores sobre políticas internas
(código de conduta, férias e home office), usando **RAG** com **reranking**.
Cada resposta mostra os trechos e as páginas dos documentos usados.

## Fluxo do pipeline
PDFs → extração por página (`pypdf`) → chunks (`RecursiveCharacterTextSplitter`)
→ embeddings → Chroma → busca por similaridade → reranking com LLM (nota 0 a 10)
→ geração da resposta com o contexto → exibição com as fontes.

## Decisões técnicas
- **Embedding multilíngue** (`paraphrase-multilingual-...`): os documentos e as
  perguntas estão em português, e esse modelo representa bem textos em vários idiomas.
- **Groq + `gpt-oss-20b` com `temperature=0`**: inferência rápida e respostas
  estáveis, escolhendo sempre as palavras mais prováveis.
- **Chunks de 1000 caracteres**: políticas são textos densos, e esse tamanho
  mantém cada regra com contexto suficiente.
- **Reranking com LLM**: melhora a ordem dos trechos recuperados.
- **Prompt**: o modelo só pode usar o contexto e deve responder
  "não encontrei" quando a informação não existir, reduzindo alucinações.

## Como rodar
1. Baixe o notebook (`.ipynb`) e abra no Google Colab.
2. Coloque os PDFs na pasta do Drive indicada em `PASTA_RH`.
3. Salve sua chave da Groq nos **Secrets** do Colab com o nome `GROQ_API_KEY`
   e ative o acesso ao notebook.
4. Execute as células em ordem: instalações, montagem do Drive e chave,
   geração do `app.py`, e por fim a célula do Streamlit com localtunnel.
5. Na célula final, copie o **IP** exibido e clique na **URL** gerada
   (`https://....loca.lt`). Na página de aviso do localtunnel, cole o IP como senha.
6. Aguarde o carregamento (a primeira execução cria o banco vetorial e
   pode demorar alguns minutos) e faça suas perguntas.

## Resultados dos testes

| # | Pergunta | Resultado |
|---|---|---|
| 1 | Quantos dias de férias tenho direito por ano? | Respondeu 30 dias, com trechos de `politica_ferias` |
| 2 | Quantos dias por semana posso trabalhar de casa? | Explicou as modalidades Integral (5 dias) e Híbrido (2 dias em casa), com trechos de `politica_home_office` |
| 3 | O que o código de conduta diz sobre conflito de interesses? | Resumiu as regras de conflito de interesses, com trechos de `codigo_conduta` |
| 4 | Qual é o valor do vale-refeição? | "Não encontrei essa informação, favor consultar seu RH." |

**Projeto desenvolvido durante o curso de RAG da Alura.**
