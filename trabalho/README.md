# Exercício 1 em Haskell

> Projeto da disciplina **Programação Funcional** — Ciência da Computação, UDESC.

## Sobre

Resolução do Exercício 1 da disciplina (enunciado em `HaskellExe1.pdf`), feita em Haskell no Replit. As funções estão em `Main.hs`, declarado como `module Lista1`, e usam recursão e expressões `if/then/else`.

## Funções

| Função | Descrição | Exemplo |
|--------|-----------|---------|
| `ehTriangulo a b c` | Diz se três medidas podem formar um triângulo | `ehTriangulo 5 3 4` → `True` |
| `tipoTriangulo a b c` | Classifica o triângulo como equilátero, isósceles ou escaleno | `tipoTriangulo 5 3 3` → `"isosceles"` |
| `triangulo a b c` | Classifica o triângulo ou retorna `"nao eh um triangulo"` | `triangulo 15 6 5` |
| `somaPares n` | Soma dos números pares entre 0 e *n* | `somaPares 8` → `20` |
| `somaPot2m m n` | Série 2⁰m + 2¹m + … + 2ⁿm | `somaPot2m 3 3` → `45` |
| `primo n` | Verifica se *n* é primo (usa a função auxiliar `aux`) | `primo 37` → `True` |
| `seriePI n` | Aproxima π pela série 4/1 − 4/3 + 4/5 − … (usa a função auxiliar `tux`) | `abs (pi - seriePI 10000) < 0.001` |

## Tecnologias

- Haskell (GHC/GHCi)
- Replit (ambiente Nix, configurado em `.replit` e `replit.nix`)

## Estrutura

```
trabalho/
├── Main.hs            # solução (module Lista1)
├── HaskellExe1.pdf    # enunciado
├── .replit            # configuração do Replit
├── replit.nix         # dependências (GHC e haskell-language-server)
├── .ghci              # prompt do GHCi
└── ghci_wrapper.sh    # script que inicia o GHCi no Replit
```

## Como executar

O arquivo não tem função `main`. Carregue-o no GHCi e chame as funções diretamente:

```bash
ghci Main.hs
```

```haskell
ghci> triangulo 5 3 4
"escaleno"
ghci> somaPot2m 6 4
186
```

## Autores

- Arthur Bertoli
