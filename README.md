<p align="center">
  <img src=".github/logo.svg" width="480" alt="Front-end 3C">
</p>

# Front-end 3C

Atividade de front-end que integra com uma API: tela de acesso, painel de usuários com edição e um "espião de rede" que mostra cada requisição feita, para estudar como token e sessão trafegam entre front e back.

## Stack

- React com Vite

## Arquitetura

- `src/App.jsx`: decide entre tela de acesso e painel conforme a sessão
- `src/components`: acesso, painel, lista e edição de usuários, log de rede
- `src/services/api.js`: chamadas à API
- `src/espiao.js`: captura das requisições para o log

## Comandos

| Comando | Para que serve |
| :-- | :-- |
| `npm install` | instala as dependências |
| `npm run dev` | sobe o front-end |
| `npm run build` | gera a versão de produção |
