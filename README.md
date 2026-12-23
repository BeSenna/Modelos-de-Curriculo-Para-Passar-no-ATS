# Modelos de currículo para ATS (LaTeX)

12 modelos de currículo em português, com exemplos preenchidos e dicas de como escrever cada seção. Cada um considera a plataforma de recrutamento (ATS) usada pela empresa.

**ATS** (*Applicant Tracking System*) é o sistema que recebe, organiza e, em alguns casos, ordena as candidaturas.

> Todos os dados dos modelos são fictícios. Projeto independente, sem vínculo com as plataformas citadas. Nenhum modelo garante aprovação ou entrevista.

## Qual modelo usar?

Clique em "Candidatar-se" e olhe o endereço da página. `gupy.io`, `greenhouse.io`, `lever.co` e `myworkdayjobs.com`, por exemplo, indicam o sistema. Não descobriu? Use o do Greenhouse, que serve como modelo geral.

| Plataforma | Modelo | PDF com dicas | O que muda |
|---|---|---|---|
| Gupy | [tex](modelos/01-gupy.tex) | [pdf](pdf-com-dicas/01-gupy.pdf) | Projetos dentro de Experiência; Formação e Cursos logo depois, pois contam na ordenação padrão. [Versão em Word](docx/01-gupy.docx) |
| Greenhouse | [tex](modelos/02-greenhouse.tex) | [pdf](pdf-com-dicas/02-greenhouse.pdf) | Cargos por extenso, arquivo de até 2,5 MB |
| Lever | [tex](modelos/03-lever.tex) | [pdf](pdf-com-dicas/03-lever.pdf) | Experiência cedo, empresa antes do cargo |
| Workday | [tex](modelos/04-workday.tex) | [pdf](pdf-com-dicas/04-workday.pdf) | Um dado por linha. Idiomas e Habilidades são preenchidos à mão no site |
| Bullhorn | [tex](modelos/05-bullhorn.tex) | [pdf](pdf-com-dicas/05-bullhorn.pdf) | Formatação mínima e disponibilidade |
| SmartRecruiters | [tex](modelos/06-smartrecruiters.tex) | [pdf](pdf-com-dicas/06-smartrecruiters.pdf) | Siglas explicadas, seu nome no nome do arquivo. [Versão em Word](docx/06-smartrecruiters.docx) |
| Quickin | [tex](modelos/07-quickin.tex) | [pdf](pdf-com-dicas/07-quickin.pdf) | Estrutura-base |
| Sólides | [tex](modelos/08-solides.tex) | [pdf](pdf-com-dicas/08-solides.pdf) | Competências comportamentais com evidências |
| Vagas.com | [tex](modelos/09-vagas-com.tex) | [pdf](pdf-com-dicas/09-vagas-com.pdf) | Roteiro para copiar, na ordem do formulário do site |
| InHire | [tex](modelos/10-inhire.tex) | [pdf](pdf-com-dicas/10-inhire.pdf) | Estrutura-base, com critérios fáceis de verificar no texto |
| Recrutei | [tex](modelos/11-recrutei.tex) | [pdf](pdf-com-dicas/11-recrutei.pdf) | Estrutura-base, uma seção para cada dado extraído |
| Abler | [tex](modelos/12-abler.tex) | [pdf](pdf-com-dicas/12-abler.pdf) | Estrutura-base, com data, empresa e cargo no mesmo padrão |

A pasta [`pdf-sem-dicas`](pdf-sem-dicas) mostra o resultado final, sem as orientações.

## Como usar

1. Baixe o `.tex` da plataforma da vaga.
2. No [Overleaf](https://www.overleaf.com), crie um projeto em branco e envie o arquivo.
3. Troque os dados fictícios pelos seus, seguindo as dicas em azul.
4. Troque `\dicastrue` por `\dicasfalse` para esconder as dicas.
5. Compile com pdfLaTeX e baixe o PDF.

Não usa LaTeX? Comece por um dos arquivos em Word da pasta [`docx`](docx) e siga a ordem e as dicas do PDF da plataforma desejada.

**PDF ou Word?** Para Gupy e SmartRecruiters, prefira DOCX: páginas das duas plataformas recomendam esse formato. A Gupy também aceita PDF. Nas demais, use PDF com texto selecionável, salvo se a vaga pedir outro formato.

Caracteres como `&`, `%`, `#`, `_` e `$` precisam de barra invertida: `C\#`, `30\%`.

## Antes de enviar

- [ ] As dicas em azul sumiram e não sobrou dado fictício.
- [ ] Copiei o texto do PDF para o bloco de notas e a ordem ficou correta.
- [ ] O nome do cargo e das tecnologias está como no anúncio.
- [ ] Tudo o que escrevi é verdade e eu consigo explicar em entrevista.
- [ ] Não incluí CPF, RG nem endereço completo.
- [ ] O arquivo tem meu nome, como `Curriculo-Nome-Sobrenome.pdf`.
- [ ] Preenchi também o perfil no site, quando a plataforma pede.

## De onde vêm as orientações

- **Gupy:** [critérios de ordenação](https://suporte.gupy.io/s/suporte/article/Como-utilizar-a-nova-ordenacao-de-candidaturas-da-Gupy?language=pt_BR), [Candidatura Rápida](https://suporte-candidatos.gupy.io/s/article/Candidatura-Rapida-O-que-e-e-como-funciona?language=pt_BR) e [boas práticas](https://www.gupy.io/blog-do-emprego/boas-praticas-curriculo-gupy)
- **Greenhouse:** [falhas na leitura do currículo](https://support.greenhouse.io/hc/en-us/articles/200989175-Unsuccessful-resume-parse)
- **Lever:** [leitura de currículos](https://help.lever.co/hc/en-us/articles/20087345054749)
- **Workday:** [documentação sobre leitura de currículos](https://doc.workday.com/admin-guide/en-us/human-capital-management/recruiting/candidates/set-up-prospects-and-candidates/hdc1552497830785.html)
- **Bullhorn:** [envio de currículos](https://kb.bullhorn.com/automation/Content/Automation/Topics/BullhornResumeUpload.html)
- **SmartRecruiters:** [glossário](https://fran.smartrecruiters.com/resources/glossary/resume-parsing) e [limite de arquivo](https://developers.smartrecruiters.com/docs/partners-post-an-application)
- **Quickin:** [extração de dados](https://intercom.help/quickin/pt-BR/articles/10072706-how-the-parse-resume-cv-data-extraction-feature-works)
- **Sólides:** [Profiler](https://solides.com.br/mapeamento-comportamental/) e [candidatura simplificada](https://ajuda.solides.com.br/hc/pt-br/articles/47708758141325-Como-funciona-a-Nova-Candidatura-Simplificada)
- **Vagas.com:** [campos do formulário](https://www.vagas.com.br/blog/?p=1403) e [estrutura de currículo em arquivo](https://www.vagas.com.br/blog/?p=999)
- **InHire:** [agente de triagem](https://help.inhire.app/pt-BR/articles/12674798-o-que-e-o-agente-de-triagem-do-inhire-e-como-ele-funciona) e [boas práticas de critérios](https://help.inhire.app/pt-BR/articles/10443397-ia-manual-de-boas-praticas)
- **Recrutei:** [o que a IA extrai do currículo](https://help.recrutei.com.br/pt-BR/articles/7437930-re-da-recrutei-inteligencia-artificial)
- **Abler:** [cadastro de candidatos](https://help.abler.com.br/cadastro-de-curr%C3%ADculo-para-candidatos-p%C3%A1gina-de-ajuda-abler) e [leitura de currículos](https://blog.abler.com.br/resume-parsing/)

As páginas da InHire e da Recrutei são voltadas a recrutadores: mostram o que o sistema lê, mas não trazem um modelo de currículo para candidatos.

O modelo do Vagas.com segue a ordem do formulário do site. Para um currículo em arquivo, a própria plataforma sugere Experiência antes de Formação. Nos demais modelos, a ordem das seções é uma recomendação deste projeto, não uma exigência das plataformas.

Consulta feita em dezembro de 2026: os sistemas mudam, e cada empresa configura o seu.

## Contribuições

Achou um erro ou tem uma fonte oficial mais recente? Abra uma *issue* ou um *pull request*.

## Licença

[MIT](LICENSE): use, adapte e compartilhe.
