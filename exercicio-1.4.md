# Exercício 1.4 — Do arquivo ao merge

Este arquivo mostra como propor uma alteração no GitHub e incorporá-la à versão principal do projeto.

1. **Criar uma branch.** A branch `exercicio-1-4` permite trabalhar neste arquivo sem alterar a `main` imediatamente.
2. **Registrar a mudança.** O comando `git add` seleciona o arquivo e `git commit` registra a alteração no histórico local.
3. **Publicar a branch.** O comando `git push` envia o commit ao GitHub.
4. **Abrir o pull request.** O comando `gh pr create` propõe incorporar a mudança à `main`. A aba *Files changed* permite conferir quais linhas serão alteradas.
5. **Integrar a mudança.** Depois da conferência, `gh pr merge --merge` incorpora a branch à `main` e registra a integração em um commit de merge.

Para verificar o resultado, abra a branch `main` e confira se este arquivo aparece ao lado do README.
