# Auditoria Operacional do Aquário Municipal de São Paulo

### Diagnóstico de qualidade da água e bem-estar animal com Python, Pandas e estatística aplicada

**Stack:** Python 3, Pandas, Plotly, Google Colab, HTML5, CSS3 e GitHub Pages.

Projeto de análise diagnóstica desenvolvido no bootcamp de **Análise de Dados da Generation Brasil**. A partir de quatro bases (qualidade da água, visitação, cadastro técnico dos tanques e ocorrências veterinárias), a análise identifica por que tubarões e corais ficam letárgicos e adoecem nos fins de semana e entrega um plano de ação para a diretoria.

**[Ver o dashboard online](https://nathalia-jacome.github.io/auditoria-aquario-sp/)**

---

## Sumário

1. [Contexto e problema de negócio](#contexto-e-problema-de-negócio)
2. [Principais resultados](#principais-resultados)
3. [Competências demonstradas](#competências-demonstradas)
4. [Dados](#dados)
5. [Pipeline e metodologia](#pipeline-e-metodologia)
6. [Stack e ferramentas](#stack-e-ferramentas)
7. [Plano de ação recomendado](#plano-de-ação-recomendado)
8. [Estrutura do repositório](#estrutura-do-repositório)
9. [Como executar](#como-executar)
10. [Limitações e cuidados](#limitações-e-cuidados)
11. [Próximos passos](#próximos-passos)
12. [Autoria](#autoria)

---

## Contexto e problema de negócio

Nos fins de semana, tubarões e corais do aquário apresentam letargia e adoecimento. Três setores apontavam causas diferentes, e a diretoria precisava de uma resposta baseada em dados:

| Hipótese | Setor que defendia | Veredito da análise |
| :--- | :--- | :--- |
| A. Erro de alimentação ou falha de filtragem | Manutenção | Rejeitada como causa primária |
| B. Hipóxia térmica (chillers insuficientes) | Veterinária | **Comprovada** |
| C. Poluição sonora dos visitantes | Operações | Agravante |

**Perguntas respondidas no estudo:** (1) qual a correlação entre temperatura e oxigênio dissolvido e por quê; (2) se visitantes e ruído se relacionam e como isso afeta os peixes; (3) por que covariância e correlação diferem; (4) quais tanques, turnos e dias concentram as anomalias; (5) quem tinha razão.

---

## Principais resultados

| Achado | Evidência |
| :--- | :--- |
| A hipóxia térmica é a causa principal | Correlação de **-0,93** entre temperatura e oxigênio dissolvido no tanque dos tubarões (**-0,79** nos quatro tanques juntos) |
| Tubarão e Recife são os mais críticos | Oxigênio abaixo de 5,5 mg/L nos outliers; o Recife lidera com 256 alertas de amônia, 80 de temperatura e 78 de oxigênio |
| O ruído é um agravante | Correlação de **+0,99** com o número de visitantes; 45 a 54 dB nos dias úteis contra 70 a 83 dB nos fins de semana |
| As anomalias se concentram nos fins de semana | 63% das 860 ultrapassagens de limite; pico no sábado à tarde (143 registros) |
| O pH não é problema | Nenhum alerta em nenhum tanque |

---

## Competências demonstradas

* **Ingestão e preparação de dados:** leitura de CSV e JSON, normalização de JSON aninhado e junção de bases por chave.
* **Estatística aplicada:** estatística descritiva, covariância, correlação de Pearson e detecção de outliers.
* **Regras de negócio em código:** auditoria de limites seguros por tanque, parâmetro, turno e dia da semana.
* **Visualização de dados:** heatmap, dispersão, boxplot, barras agrupadas e gráfico de eixo duplo.
* **Comunicação para a diretoria:** relatório executivo, dashboard web e plano de ação com responsáveis e metas.

---

## Dados

Dados do estudo de caso proposto no bootcamp, período de 01/01 a 29/06/2026.

| Arquivo | Formato | Registros | Conteúdo |
| :--- | :--- | :--- | :--- |
| `qualidade_agua.csv` | CSV | 1.440 | Medições por tanque e turno: temperatura, oxigênio dissolvido, pH, salinidade, amônia, turbidez e status da filtragem |
| `visitacao_diaria.csv` | CSV | 180 | Visitantes, temperatura externa, ruído médio (dB), ração consumida (kg) e receita (R$) por dia |
| `tanques_recintos.json` | JSON | 4 | Cadastro técnico: volume, capacidade de animais, limite de amônia e faixas seguras de temperatura, oxigênio e pH |
| `ocorrencias_veterinarias.json` | JSON | 208 | Índice de estresse (2 a 10) com temperatura, oxigênio e ruído registrados |

As bases se conectam por `tanque_id` (qualidade e cadastro técnico) e por `data` (qualidade e visitação).

---

## Pipeline e metodologia

```text
[CSV e JSON em /data] ──► [Pandas: leitura, junção e regras de limite]
                                      │
                                      ▼
                       [Estatística: describe, corr, cov, outliers]
                                      │
                                      ▼
                          [Plotly: 4 gráficos + perfil de risco]
                                      │
                       ┌──────────────┴──────────────┐
                       ▼                             ▼
          [Relatório executivo (PDF)]      [Dashboard HTML (Pages)]
```

1. **Ingestão:** leitura das quatro bases com `pd.read_csv` e `pd.read_json`, seguida de `describe()` para conhecer escala e distribuição.
2. **Estatística descritiva:** matrizes de correlação (`.corr()`) e covariância (`.cov()`) para qualidade da água, e correlação para visitação e ocorrências.
3. **Cruzamento de bases:** média diária de amônia e turbidez (`groupby`) unida à ração consumida (`merge`) para testar a hipótese de alimentação.
4. **Auditoria de limites:** `json_normalize` no cadastro técnico (faixas seguras aninhadas), `merge` por `tanque_id` e criação de flags booleanas para temperatura, pH, oxigênio e amônia.
5. **Análise temporal:** conversão com `to_datetime`, dia da semana com `dt.day_name()` e soma das anomalias por dia e turno.
6. **Visualização:** quatro gráficos solicitados no relatório mais o perfil de risco por dia da semana e turno.
7. **Comunicação:** relatório executivo em PDF e dashboard em HTML publicado no GitHub Pages.

---

## Stack e ferramentas

| Categoria | Ferramenta | Como foi usada |
| :--- | :--- | :--- |
| Linguagem | Python 3 | Análise, regras de limite e organização do fluxo |
| Manipulação de dados | Pandas | `read_csv`, `read_json`, `json_normalize`, `merge`, `groupby`, `describe`, `corr`, `cov` e funções de data |
| Visualização | Plotly Express e Graph Objects | Heatmap de correlação (`imshow`), dispersão, boxplot, barras agrupadas e gráfico de eixo duplo (`make_subplots`) |
| Ambiente | Google Colab | Desenvolvimento e execução do notebook |
| Front-end | HTML5, CSS3 e SVG | Dashboard estático e responsivo, com modo escuro, gráficos em SVG puro e sem dependências externas |
| Versionamento e publicação | Git, GitHub e GitHub Pages | Controle de versão e hospedagem do dashboard |
| Apoio | IA generativa | Código dos gráficos e do dashboard, revisado e validado pela equipe |

**Técnicas aplicadas:** estatística descritiva, covariância versus correlação de Pearson, outliers pelo critério do intervalo interquartil (boxplot), auditoria de limites por regras e análise de variáveis que variam juntas.

---

## Plano de ação recomendado

| Medida | Ação | Responsável | Meta |
| :--- | :--- | :--- | :--- |
| Termorregulação e chillers | Trocar compressores antigos por unidades de alta eficiência, com chiller reserva automático e controle independente nos tanques Tubarão e Recife | Manutenção e Engenharia | Água abaixo de 25 °C |
| Atenuação acústica | Limite de visitantes por faixa horária nos fins de semana, carpete de absorção acústica, barreiras visuais e monitoria contra batidas nos vidros | Operações e Monitoria | Ruído abaixo de 65 dB |
| Aeração automatizada | Difusores de microbolhas ligados à telemetria, acionados quando o oxigênio chegar a 6,8 mg/L nos tanques críticos | Biologia e Manutenção | Oxigênio sempre acima de 6,5 mg/L |

---

## Estrutura do repositório

```text
auditoria-aquario-sp/
├── README.md
├── data/
│   ├── qualidade_agua.csv
│   ├── visitacao_diaria.csv
│   ├── tanques_recintos.json
│   └── ocorrencias_veterinarias.json
├── analise_diagnostica_aquario.ipynb
│   
├── relatorio_executivo_aquario.pdf
└── docs/
    └── index.html          # dashboard publicado no GitHub Pages
```

---

## Como executar

**Opção 1: Google Colab (sem instalar nada).** Abra o notebook no Google Colab (Arquivo > Fazer upload do notebook) e execute as células em ordem. O notebook lê os dados da pasta `data/` deste repositório pela internet.

**Opção 2: localmente.**

1. Baixe ou clone este repositório e entre na pasta do projeto.
2. Instale as dependências:
   ```bash
   pip install pandas plotly requests jupyter
   ```
3. Abra `notebooks/analise_diagnostica_aquario.ipynb` e execute as células em ordem (é preciso ter conexão com a internet para ler os dados).

**Dashboard:** abra `docs/index.html` no navegador ou acesse o link no topo.

---

## Limitações e cuidados

* **Correlação não prova causa.** A conclusão combina os números com o mecanismo físico: água mais quente retém menos oxigênio dissolvido.
* **O valor -0,93 é do tanque dos tubarões.** Com os quatro tanques juntos, a correlação entre temperatura e oxigênio é -0,79.
* **Variáveis que variam juntas.** Ração, amônia, turbidez, ruído e visitantes aumentam nos mesmos dias. Com esses dados, não é possível separar totalmente o efeito de cada um.
* **Janela de análise:** seis meses (janeiro a junho de 2026).

---

## Próximos passos

* Testar a hipótese de filtragem diretamente com a coluna `status_filtragem`, que existe na base e ainda não foi explorada.
* Isolar o efeito do fim de semana com uma análise multivariada (por exemplo, regressão).
* Transformar as verificações de limite em funções reutilizáveis, para rodar sobre novos dados de telemetria.

---

## Autoria

**Nathalia Jacome**
Estudante de Análise de Dados (Generation Brasil)

Projeto desenvolvido em equipe com Daniel, Yuri e Thais.

