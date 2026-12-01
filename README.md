<div align="center">

<img src="resources/icon.svg" width="96" alt="Ícone do Semestre" />

# Semestre

**Provas, trabalhos e notas do semestre num app híbrido.**<br />
Você cadastra as matérias e as entregas, lança as notas, e o app mostra quanto falta tirar para passar.

[![Ionic](https://img.shields.io/badge/Ionic-8-3880FF?logo=ionic&logoColor=white)](https://ionicframework.com/)
[![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white)](https://capacitorjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)

### [Abrir o app online →](http://2.25.95.101:8090)

<img src="docs/screens/desktop.png" alt="O app aberto no computador: o celular em cima de um quadro-verde com os requisitos do projeto" />

</div>

## Telas

<table>
  <tr>
    <td align="center"><img src="docs/screens/inicio.png" width="200" alt="Tela de matérias" /></td>
    <td align="center"><img src="docs/screens/materia.png" width="200" alt="Detalhe de Banco de Dados" /></td>
    <td align="center"><img src="docs/screens/agenda.png" width="200" alt="Agenda" /></td>
    <td align="center"><img src="docs/screens/escuro-materia.png" width="200" alt="Detalhe no tema escuro" /></td>
  </tr>
  <tr>
    <td align="center"><b>Matérias</b><br /><sub>próxima prova e o que está pendente</sub></td>
    <td align="center"><b>Matéria</b><br /><sub>entregas, notas e calculadora</sub></td>
    <td align="center"><b>Agenda</b><br /><sub>tudo agrupado por prazo</sub></td>
    <td align="center"><b>Tema escuro</b><br /><sub>segue o sistema ou é escolhido em Ajustes</sub></td>
  </tr>
</table>

## O que dá para fazer

- **Cadastrar matérias** com nome, professor, ícone e cor.
- **Adicionar entregas** do tipo prova, trabalho ou atividade, cada uma com prazo.
- **Marcar como entregue e lançar a nota.** A média da matéria atualiza na hora.
- **Ver quanto precisa tirar.** A calculadora usa média 5, 6 ou 7 e faz a conta só com as entregas que ainda estão sem nota.
- **Acompanhar a agenda**, que separa as entregas em atrasadas, hoje, próximos 7 dias e mais pra frente.
- **Excluir entregas** arrastando o item para o lado.
- **Trocar o tema e a média de aprovação** em Ajustes, restaurar os dados de exemplo ou apagar tudo.

No primeiro acesso o app já abre com quatro matérias de exemplo, para ninguém começar de uma tela vazia.

## Requisitos do trabalho

| Requisito | Onde está |
| --- | --- |
| Identidade visual: cores, nome, ícone e interface | Paleta de quadro-verde com giz amarelo em [`variables.css`](src/theme/variables.css), fontes Bricolage Grotesque e Caveat, ícone em [`resources/`](resources) e manifest para instalar no celular |
| Pelo menos 3 telas com navegação | Matérias, Nova matéria, Detalhe, Agenda e Ajustes, com abas e rotas do `IonReactRouter` em [`App.tsx`](src/App.tsx) |
| Componentização | 15 componentes em [`src/components`](src/components), reaproveitados entre as telas |
| Persistência com `@capacitor/preferences` | [`services/storage.ts`](src/services/storage.ts) salva as matérias e os ajustes a cada mudança |

### Conceitos de React usados

| Conceito | Exemplo no projeto |
| --- | --- |
| Componentes e JSX | [`TaskItem`](src/components/TaskItem.tsx), [`SubjectRow`](src/components/SubjectRow.tsx), [`GradeCalculator`](src/components/GradeCalculator.tsx) |
| Props | `TaskItem` recebe a entrega e as funções `onToggle` e `onRemove` |
| State | [`TaskForm`](src/components/TaskForm.tsx) guarda o título, o tipo e o prazo com `useState` |
| Effects | [`SubjectsContext`](src/context/SubjectsContext.tsx) carrega os dados ao abrir e salva quando eles mudam |
| Hooks próprios | [`useGradePrompt`](src/hooks/useGradePrompt.ts) e [`useThemeClass`](src/hooks/useThemeClass.ts) |
| Context | `SubjectsContext` e `SettingsContext` compartilham os dados entre as telas |
| Renderização reativa | Ao lançar uma nota, a média, a calculadora e a tela inicial mudam juntas |

## Como os dados são salvos

Tudo fica no próprio aparelho, sem servidor e sem banco de dados. No celular o Capacitor usa o armazenamento nativo; no navegador ele usa o `localStorage`.

```ts
export async function saveSubjects(subjects: Subject[]) {
  await Preferences.set({ key: SUBJECTS_KEY, value: JSON.stringify(subjects) });
}
```

O contexto salva sempre que a lista de matérias muda:

```ts
useEffect(() => {
  if (ready) saveSubjects(subjects).catch(() => undefined);
}, [subjects, ready]);
```

## Estrutura

```
src
├── components   peças de interface reaproveitadas
├── context      estado global das matérias e dos ajustes
├── data         matérias de exemplo
├── hooks        useGradePrompt e useThemeClass
├── pages        uma página por tela
├── services     leitura e escrita com Preferences
├── theme        cores, fontes e estilos
├── types        tipos de matéria, entrega e ajustes
└── utils        datas, notas e agenda
```

## Rodando no computador

Precisa do Node 20 ou mais novo.

```bash
npm install
npm run dev
```

Abre em `http://localhost:5173`. No computador o app aparece dentro de um celular; em tela pequena ele ocupa a tela toda.

Para gerar o build de produção:

```bash
npm run build
```

## Rodando no Android

```bash
npm run build
npx cap add android
npx cap sync
npx cap open android
```

## Online

O app está publicado numa VPS e abre direto pelo navegador, inclusive no celular: **http://2.25.95.101:8090**

Como não tem back-end, o servidor só entrega os arquivos do build. Cada pessoa que abre o link tem os próprios dados, salvos no aparelho dela.

Também dá para subir com Docker, que serve o build com nginx:

```bash
PORT=80 docker compose up -d --build
```

## Stack

- **Ionic 8** com **React 18**, para os componentes de interface com cara de app
- **React Router 5**, pelo `@ionic/react-router`, para as rotas e as abas
- **Capacitor 7** com `@capacitor/preferences`, para rodar no celular e guardar os dados
- **TypeScript 5** e **Vite 5**
- **Ionicons**, Bricolage Grotesque e Caveat
