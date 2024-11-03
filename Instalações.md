## Sistemas Operacionais Suportados
- [Ubuntu](https://github.com/AoShinRO/brHades/wiki/Instalar-no-Ubuntu)
- [Debian](https://github.com/AoShinRO/brHades/wiki/Instalando-no-Debian)
- [FreeBSD](https://github.com/AoShinRO/brHades/wiki/Instalando-no-FreeBSD)
- [Windows](https://github.com/AoShinRO/brHades/wiki/Instalando-no-Windows)

Ou está apenas procurando o guia de [instalação do MySQL](https://github.com/AoShinRO/brHades/wiki/Instalando-MySQL)? 

## Clonagem Opcional

Caso queira ter sua própria versão bifurcada (fork) mas ainda receber atualizações do repositório principal do rAthena, siga os passos abaixo.

### Fork no GitHub

1. Faça um **fork** deste repositório para sua conta do GitHub.

2. Liste o repositório remoto configurado atualmente para seu fork:

   ```bash
   git remote -v
   ```

3. Especifique um novo repositório remoto `upstream` que será sincronizado com seu fork:

   ```bash
   git remote add upstream https://github.com/AoShinRO/brHades.git
   ```

4. Verifique o novo repositório `upstream` que você especificou para o fork:

   ```bash
   git remote -v
   ```

   Agora, você deve ver o repositório principal do brhades além do seu repositório fork.

5. Quando quiser obter atualizações do brhades, execute:

   ```bash
   git pull upstream master
   ```

> Lembre-se de que o brhades está sob a licença **GNU GPLv3**.
