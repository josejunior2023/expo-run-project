# Expo Run

## Sobre o app

O **Expo Run** é um aplicativo mobile desenvolvido com foco em pessoas que desejam registrar suas corridas e caminhadas diárias. Ele oferece uma forma simples e eficiente de acompanhar o histórico de atividades físicas, contribuindo para uma vida mais saudável e ativa.

O objetivo principal é permitir o **cadastro de corridas/caminhadas**, armazenando informações como **data, distância percorrida, tempo gasto** e **tipo de atividade**.

### Funcionalidades básicas (prioritárias)

- [ ] Cadastro de atividades (corrida ou caminhada)
- [ ] Listagem das atividades realizadas
- [ ] Visualização de detalhes de cada atividade
- [ ] Edição e exclusão de atividades
- [ ] Armazenamento local persistente

### Funcionalidades adicionais (trabalhos futuros)

- [ ] Modo escuro
- [ ] Estatísticas e gráficos de desempenho
- [ ] Integração com sensores ou GPS para registro automático
- [ ] Login e sincronização com nuvem
- [ ] Compartilhamento de atividades nas redes sociais
---

## Protótipos de tela

Os protótipos das telas foram criados no Figma e estão disponíveis para visualização pública no link abaixo:

🔗 [Visualizar protótipos no Figma](https://www.figma.com/design/075yvLlPOiRzgAsYqLGvvn/ExpoRun?node-id=0-1&t=Fale50mtGuy80kl5-1)

> Obs: Os fluxos de navegação entre telas foram simulados com interatividade básica.

---

## Modelagem do banco

A modelagem do banco de dados foi elaborada considerando um armazenamento local (ainda será definido).

Você pode visualizar o diagrama da modelagem no link abaixo:

🔗 [Visualizar modelagem do banco](https://drive.google.com/file/d/1rPXMXh9e0qcAQ3er2hhcIwciViV8SmQ1/view?usp=sharing)


**Entidades principais:**

- **Atividade**
  - id 
  - tipo (corrida | caminhada)
  - data
  - duração (minutos)
  - distância (km)

---

## Planejamento de sprints

| Sprint | Período | Requisitos planejados |
|--------|---------|------------------------|
| Sprint 1 | Semana 1 | Definir escopo, criar repositório, iniciar protótipos de tela |
| Sprint 2 | Semana 2 | Implementar cadastro e listagem de atividades |
| Sprint 3 | Semana 3 | Implementar edição/exclusão de atividades |
| Sprint 4 | Semana 4 | Implementar armazenamento local e ajustes visuais |
| Sprint 5 | Semana 5 | Adicionar tela de estatísticas básicas e testes |
| Sprint 6 | Semana 6 | Refatoração, melhorias e ajustes finais |

> O planejamento está sujeito a ajustes conforme a evolução do projeto.

---

## Ambiente de desenvolvimento e ferramentas

Este repositório se refere à versão **mobile** do projeto **Expo Run**, desenvolvido utilizando:

- [Expo (React Native)](https://expo.dev/)
- [React Navigation](https://reactnavigation.org/)
- Testado em: Android via Expo Go

---

## Executando o projeto

1. Clone o repositório:
   
git clone https://github.com/josejunior2023/expo-run-project

cd expo-run

2. Instale as dependências:

npm install

3. Inicie o projeto com o Expo:

npx expo start

> Obs: Será aberto um QR Code no terminal que pode ser escaneado com o app Expo Go para executar o app no celular.
---
Licença

MIT License
---
