# ATS Radar — Otimizador de Currículos para Filtros de Triagem (ATS)

🔗 **Aplicação publicada:** [Acesse o ATS Radar aqui](https://ats-radar.lovable.app)

## 🎯 Problema Resolvido
Muitos candidatos qualificados — especialmente profissionais em transição de carreira para a área de Tecnologia — são descartados automaticamente antes mesmo de um recrutador ler seus currículos. Isso ocorre porque os sistemas **ATS (Application Tracking System)** filtram perfis com base em palavras-chave exatas, estrutura limpa (coluna única) e alinhamento direto com a descrição da vaga.

O **ATS Radar** resolve esse gargalo comparando o texto do currículo com a descrição da vaga, diagnosticando lacunas reais e gerando uma versão reestruturada e exportável em **PDF** e **`.DOCX`**.

> **Princípio Ético da Ferramenta:** A aplicação otimiza a forma como o candidato apresenta suas habilidades e conecta sua experiência aos requisitos da vaga, mas **nunca inventa cargos, diplomas ou experiências que a pessoa não possui**.

---

## ⚙️ Como a Análise Funciona
1. **Entrada de Dados:** O usuário cola a descrição completa da vaga e o texto atual do seu currículo.
2. **Extração e Diagnóstico:** O sistema identifica os termos-chave exigidos pela vaga, calcula o percentual de compatibilidade (*Match Score*) e separa visualmente as palavras-chave encontradas das ausentes.
3. **Reestruturação ATS-Friendly:** Gera uma versão limpa em coluna única (sem tabelas ou elementos gráficos que quebram leitores automáticos), destacando resumo profissional, competências, experiências e projetos.
4. **Validação e Exportação:** Permite reavaliar o currículo gerado com um clique para comparar o antes e o depois, além de exportar o documento em **PDF**, **`.DOCX`** ou texto limpo.

---

## 📸 Evidências de Uso

### Diagnóstico de Compatibilidade e Palavras-Chave
![Diagnóstico ATS Radar](./preview-analise.png)

### Currículo Otimizado e Exportação (PDF / .DOCX)
![Currículo Gerado ATS Radar](./preview-curriculo.png)

---

## 🧠 Mega Prompt Inicial Utilizado
Para estruturar a aplicação no **Lovable** utilizando **React, TypeScript, Tailwind CSS e shadcn/ui**, foi utilizado o seguinte prompt base:

```markdown
# Projeto: ATS Radar — Otimizador de Currículos para Tecnologia e Transição de Carreira
Crie uma aplicação web moderna e minimalista chamada ATS Radar utilizando Tailwind CSS e componentes shadcn/ui (Cards, Badges, Progress, Button, Textarea).
Paleta de cores: Fundo Slate 50 (#F8FAFC), Cards brancos (#FFFFFF), Primária Indigo 600 (#4F46E5), Sucesso Emerald 500 (#10B981) e Alerta Amber 500 (#F59E0B).
Fluxo:
1. Header minimalista com botão "Preencher com Exemplo Real".
2. Grid de 2 colunas: Descrição da Vaga + Texto do Currículo + Seletor de foco.
3. Painel de Resultados: Score de Match ATS, Badges verdes (palavras encontradas), Badges âmbar (ausentes) e Currículo Otimizado em coluna única com exportação.
Regra de Ouro visível na tela: nunca inventar experiências que o candidato não possui.
