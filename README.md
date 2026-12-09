# React Native Tasks

## Sobre o projeto

Aplicativo mobile para organizar tarefas do dia a dia. Permite criar, editar, concluir e excluir tarefas, cada uma com uma prioridade (alta, média ou baixa). As tarefas ficam salvas no próprio aparelho, então continuam lá quando o app é fechado.

## Arquitetura

O app tem uma tela principal e é organizado em camadas de componentes:

- **Tela (`src/screens`)**: a `HomeScreen` monta a lista de tarefas e o formulário.
- **Hook de estado (`src/hooks/useTasks.ts`)**: concentra a lógica das tarefas (criar, editar, concluir, excluir) e salva tudo no AsyncStorage.
- **Componentes (`src/components`)**: componentes base reutilizáveis (botão, card, campo de texto, diálogo, toast) e componentes específicos de tarefas (formulário, item, seletor de prioridade).
- **Design system (`src/design`)**: tokens de cor, tipografia, espaçamento, raio, sombra e ícones.
- **Estilos, tipos e utilitários (`src/styles`, `src/types`, `src/utils`)**: estilos por área, o tipo `Task` e funções auxiliares.

## Diagrama

![Diagrama de arquitetura do react-native-tasks](docs/arquitetura.svg)

## Linguagens e tecnologias

<table>
  <tr>
    <td align="center"><b>Linguagens</b></td>
    <td>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Mobile</b></td>
    <td>
      <img src="https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=white" alt="React Native">
      <img src="https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white" alt="Expo">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Armazenamento</b></td>
    <td>
      <img src="https://img.shields.io/badge/AsyncStorage-20232A?style=flat" alt="AsyncStorage">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Interface</b></td>
    <td>
      Componentes próprios, sem biblioteca externa de UI
    </td>
  </tr>
</table>

## Como executar

Pré-requisitos: Node.js e o app Expo Go no celular (ou um emulador Android/iOS).

```bash
npm install
npm run start
```

Depois, escaneie o QR Code com o Expo Go. Outros scripts:

```bash
npm run android
npm run ios
npm run web
npm run typecheck
```

## Estrutura de pastas

```text
.
├── App.tsx              # ponto de entrada
└── src/
    ├── components/
    │   ├── base/        # componentes reutilizáveis
    │   └── tasks/       # componentes de tarefas
    ├── design/tokens/   # tokens do design system
    ├── hooks/           # useTasks
    ├── screens/         # HomeScreen
    ├── styles/          # estilos por área
    ├── types/           # tipo Task
    └── utils/           # funções auxiliares
```

## Detalhes do projeto

Cada tarefa tem o formato:

```ts
type Task = {
  id: string;
  title: string;
  priority: 'low' | 'medium' | 'high';
  isCompleted: boolean;
};
```

Na primeira execução o app começa com duas tarefas de exemplo. Os dados salvos são validados ao carregar, e dados inválidos são descartados.
