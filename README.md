# Future Skills Lab - Sistema de Recomendações de Carreira

##  Visão Geral e Propósito

O **Future Skills Lab** é um sistema desenvolvido em Python orientado a objetos que organiza e analisa perfis profissionais do futuro, gerando recomendações personalizadas de carreiras, trilhas de aprendizado e áreas de aprimoramento.

O sistema foi desenvolvido para ajudar profissionais a identificar carreiras alinhadas com suas competências técnicas e comportamentais, além de sugerir caminhos de desenvolvimento baseados em gaps identificados.

### Funcionalidades Principais

-  Cadastro e edição de perfis profissionais
-  Avaliação de competências técnicas e comportamentais (0-10)
-  Recomendação de 2-3 carreiras do futuro alinhadas ao perfil
-  Sugestão de trilhas de aprendizado personalizadas
-  Identificação de áreas de aprimoramento com dicas práticas
-  Persistência de dados em formato JSON
-  **Interface CLI (Command Line Interface) intuitiva**
-  **Interface Web moderna (Frontend Flask)**

---

##  Como Rodar Localmente

### Pré-requisitos

- Python 3.11 ou superior
- Sistema operacional: Windows, Linux ou macOS
- (Opcional) Flask para interface web

### Opção 1: Interface CLI (Sem dependências)

1. **Clone ou baixe o repositório**
   ```bash
   cd future_skills_lab
   ```

2. **Execute o programa CLI**
   ```bash
   python src/main.py
   ```

   **Nota:** O CLI não requer dependências externas! Usa apenas a biblioteca padrão do Python.

### Opção 2: Interface Web (Recomendado - Mais Moderno)

1. **Clone ou baixe o repositório**
   ```bash
   cd future_skills_lab
   ```

2. **Crie um ambiente virtual (recomendado)**
   ```bash
   python -m venv .venv
   ```

3. **Ative o ambiente virtual**
   
   **Windows (PowerShell):**
   ```powershell
   .venv\Scripts\Activate.ps1
   ```
   
   **Windows (CMD):**
   ```cmd
   .venv\Scripts\activate.bat
   ```
   
   **Linux/macOS:**
   ```bash
   source .venv/bin/activate
   ```

4. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```

5. **Execute o servidor web**
   ```bash
   python app.py
   ```

6. **Acesse no navegador**
   ```
   http://127.0.0.1:5000
   ```

   Você verá uma interface web moderna e interativa com todas as funcionalidades!

---

##  Estrutura de Pastas e Classes

```
future_skills_lab/
├── README.md                 # Este arquivo
├── ENTREGA.txt              # Template para informações de entrega
├── requirements.txt         # Arquivo de dependências (Flask para web)
├── app.py                   # Aplicação Flask (frontend web)
├── data/
│   └── perfis.json         # Arquivo de persistência (exemplo com 2 perfis)
├── templates/              # Templates HTML (frontend web)
│   ├── base.html
│   └── index.html
├── static/                 # Arquivos estáticos (CSS, JS)
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── src/
│   ├── main.py             # Ponto de entrada CLI
│   ├── models/             # Módulo de modelos (classes de dados)
│   │   ├── __init__.py
│   │   ├── competencia.py  # Classe Competencia
│   │   ├── perfil.py       # Classe Perfil
│   │   └── carreira.py     # Classe Carreira
│   ├── services/           # Módulo de serviços (lógica de negócio)
│   │   ├── __init__.py
│   │   └── motor_recomendacao.py  # Classe MotorRecomendacao
│   └── io/                 # Módulo de I/O (persistência e CLI)
│       ├── __init__.py
│       ├── storage.py      # Funções de salvar/carregar JSON
│       └── cli.py          # Classe CLI (interface de linha de comando)
└── tests/
    └── test_regras_basicas.py  # Testes opcionais
```

### Classes Principais

#### `Competencia`
Representa uma competência técnica ou comportamental com nota de 0 a 10.

**Atributos:**
- `nome` (str): Nome da competência
- `tipo` (str): 'técnica' ou 'comportamental'
- `nota` (float): Nota de 0 a 10

**Métodos principais:**
- `normalizar()`: Normaliza a nota para 0-1
- `to_dict()`: Serializa para dicionário
- `from_dict()`: Deserializa de dicionário

#### `Perfil`
Representa um perfil profissional com competências avaliadas.

**Atributos:**
- `nome` (str): Nome da pessoa
- `idade` (int): Idade
- `competencias` (Dict[str, Competencia]): Dicionário de competências

**Métodos principais:**
- `atualizar_competencia()`: Adiciona/atualiza uma competência
- `calcular_media()`: Calcula média geral das competências
- `calcular_media_por_tipo()`: Calcula média por tipo (técnica/comportamental)
- `gerar_resumo()`: Gera resumo textual do perfil

#### `Carreira`
Representa uma carreira do futuro com competências-chave e pesos.

**Atributos:**
- `nome` (str): Nome da carreira
- `descricao` (str): Descrição da carreira
- `competencias_chave` (Dict[str, float]): Competências com pesos (soma ~1.0)

**Métodos principais:**
- `get_peso()`: Obtém peso de uma competência
- `carregar_carreiras_padrao()`: Carrega 10 carreiras pré-configuradas

#### `MotorRecomendacao`
Motor de análise e recomendação de carreiras.

**Métodos principais:**
- `analisar_perfil()`: Calcula pontuações normalizadas por carreira
- `sugerir_carreiras()`: Retorna top N carreiras (matching ponderado)
- `identificar_gaps()`: Identifica competências com nota < 6 e peso >= 0.15
- `sugerir_trilhas()`: Mapeia gaps para trilhas de aprendizado
- `gerar_recomendacoes_completas()`: Gera todas as recomendações

---

##  Como Usar

### Interface Web (Recomendado)

A interface web oferece uma experiência moderna e intuitiva:

1. **Cadastrar Perfil:** Use sliders interativos para avaliar suas competências
2. **Avaliar Perfil:** Clique em "Avaliar" para ver recomendações completas
3. **Ver Carreiras:** Explore todas as 10 carreiras disponíveis
4. **Gerenciar Perfis:** Visualize, avalie ou delete seus perfis cadastrados

A interface é totalmente responsiva e funciona em desktop e mobile!

### Interface CLI

Ao executar o programa CLI (`python src/main.py`), você verá o seguinte menu:

```
============================================================
  FUTURE SKILLS LAB - Sistema de Recomendações de Carreira
============================================================

Menu Principal:
  1. Cadastrar/Editar perfil
  2. Avaliar perfil e gerar recomendações
  3. Listar carreiras e competências
  4. Salvar dados
  5. Carregar dados
  6. Sair
```

### Exemplos de Uso

#### 1. Cadastrar um Perfil

1. Escolha a opção **1** no menu
2. Digite o nome e idade
3. Avalie cada competência com nota de 0 a 10:
   - **Competências Técnicas:** lógica, programação, dados/IA, pensamento analítico
   - **Competências Comportamentais:** criatividade, colaboração, adaptabilidade, comunicação, curiosidade, resolução de problemas

**Exemplo:**
```
Nome: João Silva
Idade: 25

 COMPETÊNCIAS TÉCNICAS:
  Lógica (0-10): 8.0
  Programação (0-10): 7.5
  Dados/IA (0-10): 6.0
  Pensamento analítico (0-10): 8.5

 COMPETÊNCIAS COMPORTAMENTAIS:
  Criatividade (0-10): 7.0
  Colaboração (0-10): 9.0
  Adaptabilidade (0-10): 8.0
  Comunicação (0-10): 7.5
  Curiosidade (0-10): 8.5
  Resolução de problemas (0-10): 8.0
```

#### 2. Avaliar Perfil e Gerar Recomendações

1. Escolha a opção **2** no menu
2. Se houver múltiplos perfis, selecione qual avaliar
3. O sistema exibirá:
   - Resumo do perfil (médias)
   - Top 2-3 carreiras sugeridas com pontuação
   - Trilhas de aprendizado recomendadas
   - Áreas de aprimoramento com dicas práticas

**Exemplo de saída:**
```
 CARRERIAS SUGERIDAS
============================================================

1. Cientista de Dados
   Pontuação: 78.50%
   Descrição: Analisa grandes volumes de dados para extrair insights...

 TRILHAS DE APRENDIZADO RECOMENDADAS
============================================================
  1. Fundamentos de Python para Dados
  2. Introdução a IA Generativa
  3. Estatística Básica para Data Science

 ÁREAS DE APRIMORAMENTO
============================================================
  • Dados/IA
    Nota atual: 6.0/10
    Relevante para: Cientista de Dados

   Dados/IA:
    → Explore datasets públicos no Kaggle
    → Experimente com ferramentas como ChatGPT API
    → Siga tutoriais de machine learning no YouTube
```

#### 3. Listar Carreiras Disponíveis

Escolha a opção **3** para ver todas as 10 carreiras do futuro disponíveis:
- Cientista de Dados
- Engenheiro de IA
- UX Researcher
- Engenheiro de Prompt
- Analista de Produto
- DevOps Engineer
- Engenheiro de Software
- Analista de Segurança Cibernética
- Especialista em Automação
- Product Manager Tech

#### 4. Salvar e Carregar Dados

- **Opção 4:** Salva todos os perfis cadastrados em `data/perfis.json`
- **Opção 5:** Carrega perfis salvos anteriormente (substitui os atuais)

**Nota:** O sistema pergunta antes de sobrescrever dados existentes.

---

##  Como Salvar/Carregar Perfis

### Salvar Perfis

1. Cadastre um ou mais perfis (opção 1)
2. Escolha a opção **4** no menu
3. Confirme a ação
4. Os perfis serão salvos em `data/perfis.json`

### Carregar Perfis

1. Escolha a opção **5** no menu
2. Confirme a ação (perfis atuais serão substituídos)
3. Os perfis serão carregados de `data/perfis.json`

### Formato do Arquivo JSON

O arquivo `perfis.json` segue este formato:

```json
{
  "perfis": [
    {
      "nome": "Nome da Pessoa",
      "idade": 25,
      "competencias": {
        "lógica": {
          "nome": "lógica",
          "tipo": "técnica",
          "nota": 8.0
        },
        ...
      }
    }
  ]
}
```

**Exemplo:** O arquivo `data/perfis.json` já contém 2 perfis fictícios para teste.

---

##  Demonstração

### Como Testar o Sistema

1. **Execute o programa:**
   ```bash
   python src/main.py
   ```

2. **Carregue os perfis de exemplo:**
   - Escolha opção **5** (Carregar dados)
   - Confirme a ação
   - Você verá 2 perfis carregados: "Ana Silva" e "Carlos Mendes"

3. **Avalie um perfil:**
   - Escolha opção **2** (Avaliar perfil)
   - Selecione "Ana Silva" (perfil com forte perfil técnico)
   - Veja as recomendações de carreiras, trilhas e áreas de aprimoramento

4. **Cadastre um novo perfil:**
   - Escolha opção **1** (Cadastrar perfil)
   - Preencha seus dados e competências
   - Avalie e compare com os perfis existentes

---

##  Créditos

**Desenvolvedor:**
- Nome: [João Victor Alves de Abreu]
- RM: [564946]

##  Notas Técnicas

### Regras de Recomendação

1. **Normalização:** `nota_normalizada = nota / 10` (range 0-1)
2. **Pontuação:** `soma(nota_normalizada × peso)` por carreira
3. **Gaps:** Competências com `nota < 6` E `peso >= 0.15`
4. **Desempate:** Prioriza carreiras com maior peso em competências comportamentais

### Competências Padrão

**Técnicas:**
- lógica
- programação
- dados/IA
- pensamento analítico

**Comportamentais:**
- criatividade
- colaboração
- adaptabilidade
- comunicação
- curiosidade
- resolução de problemas

---

## 🐛 Solução de Problemas

### Erro: "ModuleNotFoundError"
**Solução:** Certifique-se de estar executando de dentro da pasta `future_skills_lab`:
```bash
cd future_skills_lab
python src/main.py
```

### Erro ao salvar/carregar JSON
**Solução:** Verifique se a pasta `data/` existe. O sistema cria automaticamente se necessário.

### Perfis não aparecem após carregar
**Solução:** Verifique se o arquivo `data/perfis.json` está no formato correto (veja exemplo fornecido).

---

##  Licença

Este projeto foi desenvolvido para fins acadêmicos.

---

