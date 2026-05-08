# 🧠 SmartVision Object Classifier

## 📌 Sobre o Projeto

O **SmartVision Object Classifier** é um sistema de classificação automática de objetos utilizando visão computacional e inteligência artificial.

O projeto foi desenvolvido para identificar, em tempo real, qual objeto está sendo detectado pela câmera dentre uma lista pré-determinada de itens treinados no modelo de IA.

A aplicação utiliza um modelo treinado através do Teachable Machine integrado com Python e OpenCV para realizar a classificação das imagens capturadas pela câmera.

Após a identificação, o sistema pode enviar sinais para um microcontrolador responsável pelo acionamento de mecanismos externos, como atuadores, sistemas de separação ou automação industrial.

Além disso, o sistema pode disponibilizar informações em uma interface web para monitoramento e visualização dos dados em tempo real.

---

# 🎯 Objetivo

O objetivo do projeto é demonstrar a integração entre:

- Inteligência Artificial
- Visão Computacional
- Sistemas Embarcados
- Automação Industrial
- Desenvolvimento Web

permitindo a identificação automática de objetos em tempo real com base em um conjunto previamente treinado.

---

# ⚙️ Tecnologias Utilizadas

## 🖥️ Software

- Python
- OpenCV
- TensorFlow / Keras
- Teachable Machine
- Serial

## 🔌 Hardware

- Arduino / ESP32
- Câmera USB
- Sensores
- Atuadores
- Esteira elétrica (opcional)

---

# 🧠 Funcionamento do Sistema

O fluxo de funcionamento ocorre da seguinte forma:

1. A câmera captura a imagem do objeto
2. O modelo de IA processa a imagem em tempo real
3. O sistema compara o objeto com as classes treinadas
4. O objeto é identificado
5. O resultado pode:
   - Ser exibido na interface web
   - Acionar dispositivos externos
   - Registrar informações do sistema

---

# 🏗️ Arquitetura do Projeto

```text
Câmera → Visão Computacional → Modelo de IA → Classificação
                                                    ↓
                                         Microcontrolador / Dashboard
```

---

# 🚀 Como Executar o Projeto

## 1️⃣ Clonar o repositório

```bash
git clone https://github.com/GustavoKenji81/VisorInteligente-ClassificadorDeObjetos.git
```

---

## 2️⃣ Instalar as dependências

```bash
pip install -r requirements.txt
```

---

## 3️⃣ Alterar modelo

- Dentro da pasta 'Model' substituir arquivo .h5 e .txt com o seu modelo treinado pelo TeachebleMachine;
- no arquivo .py ajustar labels treinadas dentro da var classe = [...];

---


## 4️⃣ Executar o sistema

```bash
python main.py
```

---

# 📊 Funcionalidades

- ✅ Detecção de objetos em tempo real
- ✅ Classificação automática via IA
- ✅ Integração com câmera
- ✅ Suporte a múltiplas classes treinadas
- ✅ Comunicação com microcontrolador
- ✅ Interface para monitoramento
- ✅ Estrutura modular para expansão

---

# 📈 Possíveis Aplicações

- Automação Industrial
- Controle de Qualidade
- Separação de Objetos
- Sistemas Inteligentes
- Robótica
- Monitoramento Automatizado

---

# 📚 Conceitos Aplicados

- Inteligência Artificial
- Machine Learning
- Visão Computacional
- Sistemas Embarcados
- Processamento de Imagens
- Automação Industrial
- Comunicação Serial
- Desenvolvimento Web

---

# 👨‍💻 Autor

### Gustavo Kenji Tsuruoka

Estudante de Engenharia da Computação com experiência em infraestrutura de TI, desenvolvimento de software, visão computacional e integração entre hardware e software.

---

# ⭐ Considerações Finais

Este projeto foi desenvolvido com foco acadêmico e prático, buscando aplicar conceitos modernos de inteligência artificial e visão computacional em um sistema funcional de classificação automática de objetos.

---