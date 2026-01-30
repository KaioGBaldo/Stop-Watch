# ⏱️ Professional StopWatch - JS State Control & Time Logic

Um cronômetro de alta precisão desenvolvido com **JavaScript puro**, focado no gerenciamento de estados dinâmicos e manipulação de arrays para registro de voltas (laps). O projeto utiliza lógica matemática para converter centésimos de segundo em uma interface de tempo legível e profissional.

---

# 📝 Resumo (Resume)
A aplicação foca no controle rigoroso do `setInterval` para atualizações a cada 10 milissegundos, garantindo precisão de centésimos. Implementei um sistema de "Toggle" que altera as funcionalidades do botão principal entre Iniciar, Pausar e Continuar, utilizando atributos personalizados no HTML para gerenciar o comportamento do software. Além disso, o sistema de marcas utiliza métodos de array para armazenar e renderizar dinamicamente o histórico de tempos registrados pelo usuário.



## 🚀 Tecnologias e Ferramentas (Tech Stack)

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-000?style=for-the-badge&logo=javascript&logoColor=F7DF1E)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![FontAwesome](https://img.shields.io/badge/Font_Awesome-Iconography-000?style=for-the-badge&logo=fontawesome&logoColor=white)](https://fontawesome.com/)
[![HTML5](https://img.shields.io/badge/HTML5-Semantic-000?style=for-the-badge&logo=html5&logoColor=E34F26)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)

## 📋 Funcionalidades em Destaque
* **Alta Precisão (Centésimos):** Cálculo preciso utilizando o resto da divisão (`%`) e arredondamento (`Math.floor`) para exibir horas, minutos, segundos e centésimos.
* **Máquina de Estados:** Lógica de botão inteligente que alterna ícones (Play/Pause) e ações baseadas no atributo `action` do elemento.
* **Sistema de Marcas (Laps):** Registro dinâmico de tempos intermediários armazenados em um array e renderizados instantaneamente no histórico.
* **Formatação Inteligente (padStart):** Uso do método `padStart(2, '0')` para garantir que o relógio mantenha o padrão visual de dois dígitos em todos os campos.
* **Reset Completo:** Função que limpa intervalos de memória, zera contadores e limpa o histórico do DOM, garantindo que não haja vazamento de memória.
* **Integração com FontAwesome:** Uso de ícones vetoriais para uma interface intuitiva e moderna.



---

# 👨‍💻 Sobre mim (About Me)
Olá, meu nome é **Kaio**, tenho 22 anos. Como meu foco principal é o **Back-End com Python**, este projeto foi vital para eu entender como gerenciar **flags e estados** em um sistema. No Python, lidamos muito com "máquinas de estado" em automações de processos; ver como isso é aplicado na interface do usuário com JavaScript reforça minha capacidade de projetar fluxos de trabalho lógicos e à prova de falhas.

### Entre em contato (Contact me)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-000?style=for-the-badge&logo=linkedin&logoColor=F7DF1E)](https://linkedin.com/in/kaio-grativol-baldo-071a74150/)
[![Instagram](https://img.shields.io/badge/Instagram-000?style=for-the-badge&logo=instagram&logoColor=F7DF1E)](https://www.instagram.com/kaiull__/)
[![GitHub](https://img.shields.io/badge/Github-000?style=for-the-badge&logo=github&logoColor=F7DF1E)](https://github.com/SeuUsuarioAqui)

---
*Projeto desenvolvido para consolidar lógica de estados e formatação avançada de dados temporais.*
