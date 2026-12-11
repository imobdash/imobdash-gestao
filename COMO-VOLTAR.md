# Versão nova (teste) e como voltar

## O que mudou
- **`novo.html`** é a versão nova: igual ao sistema de hoje, mais o painel
  **"O que fazer agora"** no Início (cobranças em atraso, vencimentos dos próximos
  7 dias e repasses pendentes, cada um com botão de ação: *Recebi* / *Repassar*).
- **`index.html` não foi alterado.** O endereço de sempre continua abrindo o sistema como está hoje.
- Nenhuma mudança no banco de dados. As duas versões usam os mesmos dados.

## Como testar
Abra https://imobdash.github.io/imobdash-gestao/novo.html (entre com o seu login normal).

## Como voltar
- **Na hora:** clique em "↩ Voltar à versão atual" no topo da versão nova,
  ou abra https://imobdash.github.io/imobdash-gestao/ normalmente.
- **Para remover a versão nova de vez:** apague o arquivo `novo.html` no GitHub
  (ou reverta o PR). O backup do estado anterior está na tag **`v6-estavel`**.
- **Se um dia a versão nova virar a principal e você quiser desfazer:** no GitHub,
  abra a tag `v6-estavel`, copie o `index.html` de lá e salve por cima do atual.
