# Avisos do The Last Fold 2

O jogo lê o arquivo [`avisos.json`](avisos.json) e mostra os avisos no botão "i" do menu. Mudou o arquivo, mudou no jogo, sem precisar de versão nova.

## Postar um aviso

1. Abra [`avisos.json`](avisos.json) e toque no lápis (Edit this file).
2. Copie um bloco `{ ... }`, cole no começo da lista e troque os textos. Entre um bloco e outro vai uma vírgula.
3. Toque em **Commit changes**. Costuma chegar ao jogo em poucos minutos.

```json
[
  {
    "icone": "novo",
    "titulo": "Fases novas",
    "texto": "O Mundo 3 está aberto.",
    "titulo_en": "New levels",
    "texto_en": "World 3 is open.",
    "data": "2027-01-15",
    "dias": 10
  },
  {
    "icone": "coracao",
    "titulo": "Obrigado por jogar!",
    "texto": "Este aviso não tem data, então some 7 dias depois de chegar ao celular."
  }
]
```

| Campo | Para que serve |
| --- | --- |
| `titulo`, `texto` | Obrigatórios. Até 60 e 400 letras. |
| `titulo_en`, `texto_en` | Para quem joga em inglês. Sem eles, aparece o português. |
| `icone` | `tsuru`, `atencao`, `festa`, `presente`, `coracao`, `novo` ou `conserto`. Emojis como ⚠️ 🎉 🎁 ❤️ ⭐ 🔧 também servem. |
| `data` | Ano-mês-dia. O aviso some 7 dias depois dessa data. |
| `dias` | Troca os 7 dias por outro número. |
| `fixa` | `true`: o aviso não some sozinho. |

O primeiro da lista fica em cima, e aparecem no máximo 8. Para tirar um aviso, apague o bloco dele. Lista vazia é `[]`.

Se o arquivo ficar com erro, o jogo continua mostrando a última lista boa. Mudar qualquer letra do título ou do texto em português faz o aviso contar como novo.

Este repositório é público: não coloque aqui nada que não possa ser visto por todos.
