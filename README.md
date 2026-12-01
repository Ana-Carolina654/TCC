# TCC

Código do Projeto de Conclusão de Curso referente ao artigo **"Criptografia Adaptativa baseada em Lógica Fuzzy para Dispositivos IoT Industriais: Custo Computacional e Segurança em um Cenário CNC simulado "**.


## Como executar o projeto

Para reproduzir o experimento completo, abra o terminal na pasta raiz do repositório e siga as etapas abaixo.

### 1. Executar a simulação e a avaliação experimental

```bash
python main.py
```

Esse comando executa a simulação, gera os dados de telemetria, calcula as métricas e realiza a comparação entre as políticas criptográficas fixa e adaptativa.

A utilização de uma semente pseudoaleatória fixa (`RANDOM_SEED = 42`) permite a reprodução dos dados simulados, embora os tempos de processamento possam variar conforme o ambiente de execução.

### 2. Executar a interface de visualização

```bash
python -m streamlit run app.py
```

Esse comando inicia a interface interativa, permitindo a visualização e a análise dos resultados experimentais.

**Observação:** caso os arquivos CSV já estejam disponíveis no repositório, a interface poderá ser executada diretamente, sem a necessidade de uma nova simulação. Entretanto, para reproduzir integralmente o experimento, é necessário executar primeiro o `main.py`.
