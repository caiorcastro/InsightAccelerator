
# 🚀 Insight Accelerator

**A Fábrica de Insights em Tempo Real**

## Entregue & Operacional

### O Desafio
Quando um briefing complexo chega, nossos times perdem dias em coleta manual de dados, consumindo recursos que deveriam estar focados em estratégia, não em tarefas repetitivas.

### A Solução
Uma verdadeira fábrica de insights que orquestra um esquadrão de IAs: modelos de ponta realizam a pesquisa e a verificação cruzada; o NotebookLM sintetiza o conhecimento em mapas mentais e vídeos; por fim, após a validação humana, o Gemini constrói o storytelling e o visual do entregável final.

## Powered by AI
- Gemini Pro
- Claude
- Perplexity
- GPT-4
- NotebookLM

### Análise: Dias vs. Horas
| Processo         | Tempo Médio |
|------------------|------------|
| Manual           | 1 a 2 Dias |
| Accelerator      | < 8 Horas  |

### Impacto Estratégico
- **AMPLIFICAÇÃO HUMANA:** Libera o time do trabalho repetitivo para focar no que só humanos fazem bem: estratégia e criatividade.
- **VALOR COMPROVADO:** Sistema em operação, utilizado para entregar 4 análises complexas no último mês.

---

## ⚙️ Ferramentas Necessárias
| Ferramenta     | Acesso                | Observações                                                      |
|---------------|----------------------|------------------------------------------------------------------|
| ChatGPT (GPT-4)| chat.openai.com      | Necessário plano pago com "Web Browsing" ativado                |
| Perplexity     | perplexity.ai        | Use modo "Copilot" + ative "Social Media" e "Real-time"         |
| Gemini         | gemini.google.com    | Ative "Search the web" antes de enviar prompts                  |
| Claude         | claude.ai            | Ative "Browse the web" no menu superior                         |
| NotebookLM     | notebooklm.google.com| Conta Google necessária                                          |
| Chrome         | google.com/chrome    | Para exportar HTML → PDF                                         |
| Editor de Texto| VS Code / Notepad++  | Para salvar HTML                                                 |

---

## 📌 Passo a Passo Detalhado

### 1. Ativar Pesquisa Avançada em Todas as IAs
**Objetivo:** Coletar dados validados por múltiplas fontes (redes sociais, notícias, BOs, métricas).

#### Como ativar pesquisa avançada:
- **ChatGPT (GPT-4):**
	- Acesse chat.openai.com, selecione GPT-4 (plano pago).
	- Vá em ⚙️ > "Enable browsing" para ativar navegação.
	- Exemplo de prompt:
		> "Realize uma pesquisa avançada sobre 'Luisa Sonza x Movida' buscando notícias dos últimos 7 dias, tendências em redes sociais, possíveis BOs e organize tudo em JSON. Não inclua opiniões pessoais, apenas dados brutos com links."

- **Perplexity:**
	- Acesse perplexity.ai, clique em "Copilot" (topo direito).
	- Em "Sources", ative "Social Media" e "Real-time".
	- Exemplo de prompt:
		> "Pesquise 'Luisa Sonza x Movida' focando em tendências virais, polêmicas recentes, métricas sociais e BOs. Liste até 5 fontes por categoria, com links e trechos relevantes."

- **Gemini:**
	- Acesse gemini.google.com, ative "Search the web" (ícone de lupa).
	- Exemplo de prompt:
		> "Faça uma busca avançada sobre 'Luisa Sonza x Movida' com últimas 72h de notícias, análise de comentários em redes sociais, dados de audiência e riscos. Formato: tabela com Fonte, Conteúdo, Sentimento, Data."

- **Claude:**
	- Acesse claude.ai, ative "Browse the web" (toggle no canto superior direito).
	- Exemplo de prompt:
		> "Utilize busca na web para coletar análises críticas, comparativos de campanhas, dados de impacto social e destaque BOs com fontes sólidas. Formato: bullet points com Fonte, Contexto, Veracidade."

---

### 2. Importar Dados para o NotebookLM e Gerar Mind Map + Vídeo
**Objetivo:** Sintetizar todos os dados em um mapa visual e resumo em áudio/vídeo.

#### Como usar o NotebookLM:
1. Acesse notebooklm.google.com e clique em "Create new notebook".
2. Clique em "Add source" > "Upload file" e selecione os arquivos .txt gerados pelas IAs.
3. Aguarde o processamento (cerca de 30 segundos).
4. Para gerar o mapa mental:
	 - No menu superior, clique em "Summarize" > "Create mind map".
	 - Prompt sugerido:
		 > "Organize todas as informações em um mapa mental com 4 ramos principais: Notícias & Tendências, Dados Sociais, Riscos & BOs, Métricas-chave. Use ícones e destaque riscos em vermelho."
5. Para gerar o vídeo resumo:
	 - Clique em "Talk to your notes" e digite:
		 > "Crie um vídeo de 2 minutos explicando a análise da campanha, com introdução, dados principais, BOs críticos e recomendações. Exporte o áudio como .mp3."

**Dica:** Se não souber o que pedir, peça ao NotebookLM: "Sugira prompts para extrair mapas mentais e resumos em vídeo a partir dos arquivos carregados."

---

### 3. Consolidar Dados Validados (Human-in-the-Loop)
**Objetivo:** Revisar o mapa mental e vídeo, destacando prioridades para o one-pager.

1. Abra o mapa mental e o vídeo no NotebookLM.
2. Revise manualmente e identifique 3–5 pontos críticos e 2–3 recomendações estratégicas.
3. Crie um arquivo consolidado (exemplo: `consolidated_summary.txt`) com os principais achados e recomendações.

**Prompt para consolidar dados:**
> "Com base nos mapas mentais e resumos das IAs, consolide os dados validados em uma versão estruturada, destacando pontos positivos, BOs críticos e recomendações finais."

---

### 4. Gerar o OnePager no Gemini
**Objetivo:** Transformar o resumo consolidado em um HTML profissional (pronto para cliente).

1. Acesse gemini.google.com, ative "Search the web".
2. Cole o conteúdo do `consolidated_summary.txt` e use o prompt:
	 > "Crie um one-pager HTML para a campanha com design moderno, seções obrigatórias (Header, Executive Summary, Key Insights, Potential Risks, Recommendations, Punchlines), métricas visuais (gráfico SVG), frases de impacto e tudo inline. Exporte apenas o código HTML."

---

### 5. Exportar para PDF Profissional
**Objetivo:** Transformar o HTML em um documento pronto para envio ao cliente.

1. Abra o HTML no VS Code ou Bloco de Notas e salve.
2. Abra o arquivo no Google Chrome.
3. Pressione Ctrl+P, selecione "Save as PDF", margens "None", layout "Portrait" e salve.

---

## ✅ Exemplo Prático (Caso Real)
**Problema:**
Time levava 5 dias para entregar uma análise de Luisa Sonza x Movida: coleta manual, formatação, revisão visual e alinhamento.

**Com o Insight Accelerator:**
- 🕒 Tempo gasto: 6 horas (incluindo revisão humana).
- 📱 Resultados: mapa mental automático, vídeo resumo, one-pager HTML em PDF.
- 💬 Feedback: "Nunca vi um briefing tão claro e rápido! Entregaram o que precisávamos em menos de 1 hora."

---

## 🚨 Dicas para NÃO Errar
- Validação humana é obrigatória: sempre revise o consolidado antes de enviar ao Gemini.
- Use nomes de arquivos consistentes (ex: nome_cliente_projeto.txt).
- Se o HTML não gerar gráficos, peça explicitamente no prompt: "Inclua um gráfico simples de sentimentos com SVG".
- Para vídeos rápidos: use Canva para juntar mindmap + áudio.

---

## ❓ FAQ - Perguntas Frequentes
- **E se as IAs derem respostas conflitantes?**
	- Priorize dados com fontes verificáveis.
- **Posso usar isso para qualquer projeto?**
	- Sim! Basta ajustar o prompt das IAs para o tema desejado.
- **Como treinar o time?**
	- Faça uma demonstração prática, peça para um analista executar o processo e revise juntos.

---

## 🌟 Por Que Isso Muda Tudo?
Não substitui humanos: libera o time de tarefas repetitivas para focar em estratégia e criatividade. O Insight Accelerator reduz o tempo de entrega de dias para horas, amplificando o valor do trabalho humano.

---

> Para mais detalhes, siga o passo a passo acima e utilize os arquivos de exemplo na pasta `/examples`.
