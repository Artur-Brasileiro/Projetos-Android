# Loja Maná: app Android para uma confecção

Um aplicativo feito para a **Maná Confecções**, uma confecção pequena, organizar o dia a
dia no celular: quanto vendeu em cada mês, quanto gastou com material e quem são os
clientes. Os dados ficam na nuvem (Firebase), então aparecem em qualquer celular com o
app.

## As três telas

A barra de ícones embaixo troca de tela.

| Tela | O que faz |
|---|---|
| **Vendas** (a tela inicial) | Lista as vendas do mês escolhido, com o saldo do mês. "Nova venda" pede data, valor e descrição. Apagar uma venda pede confirmação. |
| **Produtos** | As compras de material: data, material, valor e quantidade em kg. Dá para incluir e apagar. |
| **Clientes** | Nome, telefone e cidade de cada cliente, com busca. Dá para incluir e apagar. |

## Como é feito

- **Kotlin** com **Jetpack Compose** e Material 3 nas telas e Navigation Compose para
  trocar de tela.
- Organizado em **MVVM**: as telas (`view`) só mostram; os `viewmodel` guardam o estado;
  os repositórios (pasta `model`) conversam com o banco.
- **Firebase Firestore** como banco na nuvem. As vendas ficam separadas por mês
  (`vendas_MM-AAAA`), com uma lista dos meses já gravados (`meses-gravados`); material e
  clientes ficam em `produtos` e `clientes`.

## Como rodar

1. Instale o [Android Studio](https://developer.android.com/studio).
2. **File → Open** e escolha a pasta `ProjetoManaConfeccoes`.
3. O app usa o arquivo `app/google-services.json` do meu projeto no Firebase. Para usar o
   seu, crie um projeto no [console do Firebase](https://console.firebase.google.com/),
   registre o app Android com o pacote `br.com.projetomanaconfeccoes`, ative o Firestore
   e troque esse arquivo pelo seu.
4. Rode num emulador ou num celular com Android 7.0 ou mais novo.

## Estrutura

```
Projetos-Android/
└── ProjetoManaConfeccoes/
    ├── app/
    │   ├── google-services.json        # ligação com o Firebase
    │   └── src/main/java/br/com/projetomanaconfeccoes/
    │       ├── data/                   # Venda, Produto, Cliente (os dados)
    │       ├── model/                  # repositórios: leitura e gravação no Firestore
    │       ├── viewmodel/              # estado de cada tela
    │       ├── view/                   # telas em Compose: vendas, produtos, clientes
    │       └── ui/theme/               # cores e fontes do app
    ├── build.gradle.kts
    └── settings.gradle.kts
```

## Licença

[MIT](LICENSE). Pode usar, copiar e modificar, desde que mantenha o aviso de autoria.
