# Pokémon Terminal RPG

Jogo de Pokémon feito em **Python** para rodar direto no terminal. Escolha o seu inicial, explore o mundo, capture Pokémon, enfrente treinadores rivais e tente se tornar um Mestre Pokémon.

> Projeto de estudo para praticar lógica de programação, orientação a objetos e persistência de dados em Python.

## Funcionalidades

- **Escolha do Pokémon inicial:** Pikachu (elétrico), Charmander (fogo) ou Squirtle (água).
- **Batalhas por turnos:** o jogo começa com um duelo contra o rival Gary, e depois você pode enfrentar inimigos aleatórios quando quiser.
- **Exploração:** percorra o mundo em busca de Pokémon e de moedas.
- **Captura:** use Pokébolas para capturar Pokémon e aumentar o seu time.
- **Pokédex:** consulte os Pokémon que você já tem.
- **Loja:** compre Pokébolas por 30 moedas cada.
- **Salvamento automático:** o progresso é salvo depois de explorar, batalhar e comprar, e é carregado quando você abre o jogo de novo.
- **Rede de segurança:** se você ficar sem Pokémon, sem Pokébolas e com menos de 30 moedas, o jogo dá 100 moedas para você recomeçar.

## Como jogar

Ao abrir o jogo, você informa o seu nome e escolhe o primeiro Pokémon. Depois, o menu principal aparece:

```
What would you like to do?
1 - Explore the world
2 - Battle an enemy
3 - View Pokédex
4 - Buy Pokeballs
0 - Exit game
```

Digite o número da opção e pressione Enter.

## Como rodar

**Requisito:** Python **3.10 ou superior** (o projeto usa `match/case`).

O jogo salva o progresso em `Projeto_Pokemon/database.db`, então clone o repositório com esse nome de pasta e rode o jogo a partir da pasta acima dela:

```bash
git clone https://github.com/OCoelho-DEV/Pokemon-Terminal-RPG.git Projeto_Pokemon
python Projeto_Pokemon/main.py
```

Não precisa instalar nenhuma biblioteca externa. O projeto usa apenas módulos da biblioteca padrão do Python (`os` e `pickle`).

> Os textos do jogo estão em inglês.

## Estrutura do projeto

| Arquivo | Para que serve |
| --- | --- |
| `main.py` | Ponto de entrada: menu principal, escolha do inicial, salvar e carregar o jogo |
| `person.py` | Classes do jogador e dos inimigos |
| `pokemon.py` | Classes dos Pokémon, separadas por tipo (elétrico, fogo e água) |
| `database.db` | Arquivo de save do jogo |
| `TODO.md` | Anotações de melhorias e tarefas futuras |

## O que este projeto pratica

- Lógica de programação e controle de fluxo (loops, condições, `match/case`)
- Orientação a objetos: classes especializadas por tipo de Pokémon
- Persistência de dados com `pickle` (salvar e carregar o progresso)
- Interação com o usuário via terminal

## Autor

**Rafael Coelho**, estudante de Ciência da Computação na UERJ.

- GitHub: [OCoelho-DEV](https://github.com/OCoelho-DEV)
- LinkedIn: [rafael-coelho-66b081379](https://www.linkedin.com/in/rafael-coelho-66b081379)
