# UniConecta

Aplicativo em Flutter que conecta os estudantes da UniCatólica — mapa do campus, mentoria, bolsas, horários, regulamentos e apoio acadêmico em um só lugar.

Projeto desenvolvido para o **Desafio X** da UniCatólica-TO.

## Funcionalidades

- **Home** — acesso rápido às principais seções do app
- **Mapa do campus** — locais e pontos de interesse da universidade
- **Mentoria** — conexão com mentores
- **Bolsas** — informações sobre bolsas de estudo
- **Horários** — grade de horários e aulas
- **Regulamentos** — normas e documentos da instituição
- **Apoio acadêmico** — suporte aos estudantes
- **Perfil** — dados do usuário

## Tecnologias

- **Flutter** e **Dart** (SDK ^3.7.2)
- **lucide_icons** para os ícones
- Material Design

## Como rodar

Pré-requisitos: Flutter SDK instalado.

```bash
flutter pub get
flutter run
```

## Estrutura

```
lib/
├── main.dart          # Rotas do app
├── colors.dart
├── screens/           # Home, mapa, mentoria, bolsas, horários, regulamentos, perfil e apoio acadêmico
├── ui/                # Cores e componentes de interface
└── widgets/           # Cards, menu, navegação e itens reutilizáveis
```

## Licença

MIT
