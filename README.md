# Alunos App: Cadastro de Alunos em Flutter

> Aplicativo mobile para cadastrar, editar e remover alunos, com os dados salvos no próprio dispositivo.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

---

## Sobre o projeto

Projeto acadêmico com um **CRUD completo** em Flutter. O app gerencia uma lista de alunos com os campos:

`Nome` · `Matrícula` · `Curso` · `Semestre` · `E-mail`

Os dados são serializados em **JSON** e salvos localmente com **`shared_preferences`**, então continuam lá depois que o app é fechado.

## Funcionalidades

- Cadastrar aluno (botão flutuante)
- Listar alunos com curso e semestre
- Editar aluno (toque no item da lista)
- Remover aluno
- Persistência local entre sessões

<!-- Dica: adicione prints do app aqui, ex: ![Lista](docs/lista.png) -->

## Tecnologias

- **Flutter** + **Dart**
- **Material Design** (`Scaffold`, `ListView.builder`, `TextField`, `FloatingActionButton`)
- **shared_preferences** para armazenamento local
- Serialização com `dart:convert` (`toJson` / `fromJson`)

## Como rodar

```bash
git clone https://github.com/whoisnathaliamelo/alunos-app.git
cd alunos-app/alunos_app
flutter pub get
flutter run
```

> Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

## Próximos passos

- [ ] Validação dos campos (e-mail, matrícula)
- [ ] Busca e filtro por curso
- [ ] Integração com uma API/banco remoto

---

Feito por [Nathalia Melo](https://github.com/whoisnathaliamelo) 