# Modelos de currículo para ATS (LaTeX)

12 modelos de currículo em português, com exemplos preenchidos e dicas de como escrever cada seção. Cada um considera a plataforma de recrutamento (ATS) usada pela empresa.

**ATS** (*Applicant Tracking System*) é o sistema que recebe, organiza e, em alguns casos, ordena as candidaturas.

> Todos os dados dos modelos são fictícios. Projeto independente, sem vínculo com as plataformas citadas. Nenhum modelo garante aprovação ou entrevista.

## Qual modelo usar?

Clique em "Candidatar-se" e olhe o endereço da página. `gupy.io`, `greenhouse.io`, `lever.co` e `myworkdayjobs.com`, por exemplo, indicam o sistema. Não descobriu? Use o do Greenhouse, que serve como modelo geral.

| Plataforma | Modelo | PDF com dicas | O que muda |
|---|---|---|---|
| Gupy | [tex](modelos/01-gupy.tex) | [pdf](pdf-com-dicas/01-gupy.pdf) | Projetos dentro de Experiência |
| Greenhouse | [tex](modelos/02-greenhouse.tex) | [pdf](pdf-com-dicas/02-greenhouse.pdf) | Cargos por extenso, arquivo de até 2,5 MB |
| Lever | [tex](modelos/03-lever.tex) | [pdf](pdf-com-dicas/03-lever.pdf) | Experiência cedo, empresa antes do cargo |
| Workday | [tex](modelos/04-workday.tex) | [pdf](pdf-com-dicas/04-workday.pdf) | Um dado por linha, como no formulário |
| Bullhorn | [tex](modelos/05-bullhorn.tex) | [pdf](pdf-com-dicas/05-bullhorn.pdf) | Formatação mínima e disponibilidade |
| SmartRecruiters | [tex](modelos/06-smartrecruiters.tex) | [pdf](pdf-com-dicas/06-smartrecruiters.pdf) | Siglas explicadas |
| Quickin | [tex](modelos/07-quickin.tex) | [pdf](pdf-com-dicas/07-quickin.pdf) | Estrutura-base |
| Sólides | [tex](modelos/08-solides.tex) | [pdf](pdf-com-dicas/08-solides.pdf) | Competências comportamentais com evidências |
| Vagas.com | [tex](modelos/09-vagas-com.tex) | [pdf](pdf-com-dicas/09-vagas-com.pdf) | Roteiro para preencher o site |
| InHire | [tex](modelos/10-inhire.tex) | [pdf](pdf-com-dicas/10-inhire.pdf) | Estrutura-base |
| Recrutei | [tex](modelos/11-recrutei.tex) | [pdf](pdf-com-dicas/11-recrutei.pdf) | Estrutura-base |
| Abler | [tex](modelos/12-abler.tex) | [pdf](pdf-com-dicas/12-abler.pdf) | Estrutura-base |

A pasta [`pdf-sem-dicas`](pdf-sem-dicas) mostra o resultado final, sem as orientações.

## Como usar

1. Baixe o `.tex` da plataforma da vaga.
2. No [Overleaf](https://www.overleaf.com), crie um projeto em branco e envie o arquivo.
3. Troque os dados fictícios pelos seus, seguindo as dicas em azul.
4. Troque `\dicastrue` por `\dicasfalse` para esconder as dicas.
5. Compile com pdfLaTeX e baixe o PDF.

Não usa LaTeX? Siga a ordem e as dicas do PDF em qualquer editor de texto.

Caracteres como `&`, `%`, `#`, `_` e `$` precisam de barra invertida: `C\#`, `30\%`.

## Antes de enviar

- [ ] As dicas em azul sumiram e não sobrou dado fictício.
- [ ] Copiei o texto do PDF para o bloco de notas e a ordem ficou correta.
- [ ] O nome do cargo e das tecnologias está como no anúncio.
- [ ] Tudo o que escrevi é verdade e eu consigo explicar em entrevista.
- [ ] Não incluí CPF, RG nem endereço completo.
- [ ] Preenchi também o perfil no site, quando a plataforma pede.

## De onde vêm as orientações

- **Gupy:** [como funciona a ordenação](https://www.gupy.io/blog-do-emprego/como-funciona-a-ordenacao-da-gupy) e [boas práticas](https://www.gupy.io/blog-do-emprego/boas-praticas-curriculo-gupy)
- **Greenhouse:** [falhas na leitura do currículo](https://support.greenhouse.io/hc/en-us/articles/200989175-Unsuccessful-resume-parse)
- **Lever:** [leitura de currículos](https://help.lever.co/hc/en-us/articles/20087345054749)
- **Workday:** [documentação sobre leitura de currículos](https://doc.workday.com/admin-guide/en-us/human-capital-management/recruiting/candidates/set-up-prospects-and-candidates/hdc1552497830785.html)
- **Bullhorn:** [envio de currículos](https://kb.bullhorn.com/automation/Content/Automation/Topics/BullhornResumeUpload.html)
- **SmartRecruiters:** [glossário](https://fran.smartrecruiters.com/resources/glossary/resume-parsing)
- **Quickin:** [extração de dados](https://intercom.help/quickin/pt-BR/articles/10072706-how-the-parse-resume-cv-data-extraction-feature-works)
- **Sólides:** [Profiler](https://solides.com.br/mapeamento-comportamental/)
- **Vagas.com:** [guia de currículo](https://www.vagas.com.br/blog/?p=1403)
- **InHire, Recrutei e Abler:** não encontramos regras públicas para candidatos. Os modelos seguem boas práticas gerais.

A ordem das seções é uma recomendação deste projeto, não uma exigência das plataformas. Consulta feita em dezembro de 2026: os sistemas mudam, e cada empresa configura o seu.

## Contribuições

Achou um erro ou tem uma fonte oficial mais recente? Abra uma *issue* ou um *pull request*.

## Licença

[MIT](LICENSE): use, adapte e compartilhe.
