# Sistema de Automacao de Rodizio de Funcoes e Cobertura Operacional

Aplicacao desenvolvida para otimizacao e automacao da alocacao de operadores em ambientes fabris e linhas de producao, garantindo o rodizio periodico de postos e a cobertura automatizada de ausencias.

---

## O Problema
A escala manual do rodizio de postos em fabricas e trabalhosa e propensa a erros, como a repeticao de funcoes pelo mesmo operador no mesmo dia (gerando fadiga excessiva) ou atrasos no remanejamento quando ocorrem faltas inesperadas, o que compromete a produtividade da linha.

## A Solucao
Um sistema inteligente que automatiza o giro dos funcionarios entre as posicoes de trabalho com base no tempo parametrizado pelo administrador. A aplicacao garante a diversificacao das tarefas no mesmo turno e conta com um algoritmo de cobertura que escala supervisores habilitados caso haja ausencia de algum operador.

### Funcionalidades Principais:
- **Parametrizacao de Tempo:** Defina o intervalo exato (ex: a cada 1h ou 2h) para a realizacao do rodizio.
- **Cadastro de Recursos:** Mapeamento completo de funcionarios, supervisores habilitados e postos de trabalho/funcoes da fabrica.
- **Regra de Unicidade:** Algoritmo que impede que um operador repita a mesma funcao mais de uma vez durante o mesmo dia.
- **Cobertura Automatizada de Faltas:** Em caso de ausencia de um operador, o sistema aloca automaticamente um supervisor qualificado para cobrir o posto sem interromper a producao.

---

## Tecnologias Utilizadas
- HTML5 / CSS3 / JavaScript (ou Python, dependendo de como você construiu essa lógica)

---

## Impacto e Beneficios
- **Ergonomia e Saude Operacional:** Reducao do risco de lesoes por esforco repetitivo (LER/DORT) atraves da rotacao de tarefas.
- **Continuidade Operacional:** Agilidade no remanejamento de pessoal em imprevistos e faltas.
- **Imparcialidade:** Distribuicao automatica e transparente das funcoes entre os colaboradores.
-
