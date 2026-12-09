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

```mermaid
flowchart LR
    U[Usuário] --> H[HomeScreen]
    H --> C[Componentes<br/>TaskForm, TaskItem, base]
    C --> D[Design system<br/>tokens]
    H --> T[useTasks<br/>regras das tarefas]
    T --> S[(AsyncStorage<br/>no aparelho)]
```

## Linguagens e tecnologias

| Tipo | Item |
| --- | --- |
| Linguagem | TypeScript |
| Framework | React Native 0.81 com React 19 |
| Plataforma | Expo SDK 54 |
| Armazenamento local | AsyncStorage |
| Interface | Componentes próprios, sem biblioteca externa de UI |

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
