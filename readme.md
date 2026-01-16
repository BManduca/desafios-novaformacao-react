# Desafios Nova Formação React <img width="20" height="20" src="./assets/react-icon.svg" />
- Este repositório foi criado e organizado com o objetivo de centralizar as resoluções e anotações dos desafios propostos na nova formação da Rocketseat para o framework React.
- Cada desafio contará com sua respectiva solução, o link de deploy para que a comunidade possa acessar e testar a aplicação, além de anotações e aprendizados registrados ao longo do desenvolvimento.

## Desafio 01 - HairDay
![](./hairday/src/assets/mockup_home_app.png)
- Nesse desafio foi desenvolvido uma aplicação chamada HairDay para agendamento de horários com foco em salões de maneira geral. O projeto permite que os usuários agendem, visualizem e gerenciem seus compromissos, com os dados sendo salvos diretamente no navegador.

#### 🚀 Tecnologias e Ferramentas
- **React com TypeScript**: Base da aplicação, garantindo robustez com tipagem estática.
- **Vite**: Build tool para um ambiente de desenvolvimento e build de alta performance.
- **Tailwind CSS**: Abordagem *utility-first* para uma estilização ágil e consistente.
- **Radix UI**: Primitivas de componentes para garantir acessibilidade e funcionalidade.
- **Day.js**: Biblioteca utilizada para a manipulação de datas e horários.
- **Biome**: Ferramenta integrada para formatação e *linting*, mantendo a qualidade do código.
- **React Router DOM**: Para o gerenciamento de rotas em uma arquitetura de Single Page Application (SPA).

#### 💡 Conceitos Aplicados
- **Arquitetura de Componentes**: A UI foi construída de forma modular e reutilizável.
- **Custom Hooks**: A lógica de negócio, como o gerenciamento de agendamentos, foi abstraída em hooks customizados.
- **Composição de Componentes**: Uso do padrão de `children` e das primitivas do Radix para criar componentes flexíveis.
- **Persistência de Estado no Cliente**: Utilização do `localStorage` do navegador para salvar os agendamentos, mantendo os dados entre as sessões.


&nbsp;

<a href="https://www.figma.com/design/mNP8BxlJlaeCDde7gmoDO5/Plataforma-de-agendamento--Community-?node-id=0-1&t=RZNeKOWAWzbDnyY6-1" target="_blank">
<img src="https://user-images.githubusercontent.com/71772559/178192253-4fe4757c-de57-4878-a38c-a483c25670b1.png" />
</a>
<a href="./hairday/" target="_blank">
<img src="https://user-images.githubusercontent.com/71772559/178192378-234b9c46-7e31-47fb-8ddf-245617d8b198.png" />
</a>
<a href="https://hairday-mand.vercel.app/" target="_blank">
<img src="https://user-images.githubusercontent.com/71772559/178192066-d52e0cf7-906e-4baa-80f3-4b49dde153c0.png" />
</a>