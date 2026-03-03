# ARCH.md — Arquitetura da Feature

## Estrutura de Pastas

```
lib/
├── main.dart                          # Entry point – registra providers
├── app/
│   └── app_root.dart                  # MaterialApp + roteamento inicial
├── core/
│   └── errors/
│       └── app_error.dart             # Exceção base compartilhada
└── features/
    └── todos/
        ├── data/
        │   ├── datasources/
        │   │   ├── todo_remote_datasource.dart   # HTTP (jsonplaceholder)
        │   │   └── todo_local_datasource.dart    # SharedPreferences
        │   ├── models/
        │   │   └── todo_model.dart               # DTO com fromJson/toJson
        │   └── repositories/
        │       └── todo_repository_impl.dart     # Implementação concreta
        ├── domain/
        │   ├── entities/
        │   │   └── todo.dart                     # Entidade pura (sem infra)
        │   └── repositories/
        │       └── todo_repository.dart          # Contrato abstrato
        └── presentation/
            ├── viewmodels/
            │   └── todo_viewmodel.dart           # Estado + lógica de UI
            ├── pages/
            │   └── todos_page.dart               # Tela principal
            └── widgets/
                └── add_todo_dialog.dart          # Diálogo de criação
```

---

## Diagrama de Fluxo

```
┌─────────────────────────────────────────────────────────────┐
│  PRESENTATION                                               │
│                                                             │
│  TodosPage / AddTodoDialog                                  │
│       │  context.read<TodoViewModel>().loadTodos()          │
│       ▼                                                     │
│  TodoViewModel  (ChangeNotifier)                            │
│       │  await _repo.fetchTodos()                           │
└───────┼─────────────────────────────────────────────────────┘
        │  TodoRepository  (abstract)
┌───────┼─────────────────────────────────────────────────────┐
│  DATA │                                                     │
│       ▼                                                     │
│  TodoRepositoryImpl                                         │
│    ├── TodoRemoteDataSource  ──► HTTP jsonplaceholder       │
│    └── TodoLocalDataSource   ──► SharedPreferences          │
└─────────────────────────────────────────────────────────────┘
        │  retorna List<Todo> (entidade domain)
        ▼
  TodoViewModel atualiza estado → notifyListeners()
        ▼
  TodosPage reconstrói via context.watch<TodoViewModel>()
```

---

## Justificativa da Estrutura

### Por que feature-first?

A organização **feature-first** agrupa todos os artefatos de uma funcionalidade
(dados, domínio, apresentação) em um único lugar. Isso facilita:

- **Navegação**: tudo sobre `todos` está em `features/todos/`.
- **Escalabilidade**: adicionar `features/auth/` ou `features/profile/` não
  afeta o código existente.
- **Remoção/substituição**: deletar uma feature não deixa resíduos espalhados
  pelo projeto.

### Camadas e responsabilidades

| Camada | Responsabilidade |
|--------|-----------------|
| `domain/entities` | Modelo de negócio puro — sem dependência de Flutter ou infra |
| `domain/repositories` | Contrato (interface) que a camada de dados deve implementar |
| `data/models` | DTO para serialização JSON; estende a entidade domain |
| `data/datasources` | Única camada que toca HTTP e SharedPreferences |
| `data/repositories` | Coordena as datasources; decide qual usar (remoto/local) |
| `presentation/viewmodels` | Mantém estado observável; não conhece `BuildContext` |
| `presentation/pages` | Lê estado do ViewModel via Provider; dispara ações |
| `presentation/widgets` | Componentes reutilizáveis sem lógica de negócio |
| `app/` | Configuração global do app (tema, rotas, MaterialApp) |
| `core/` | Código transversal (erros, utilitários) sem pertencer a uma feature |

### Decisões de responsabilidade

**UI → nunca chama HTTP nem SharedPreferences diretamente.**  
`TodosPage` e `AddTodoDialog` conhecem apenas `TodoViewModel`. Toda
comunicação com infraestrutura passa pelas camadas data.

**ViewModel → não conhece Widgets nem BuildContext.**  
`TodoViewModel` expõe apenas estado primitivo (`isLoading`, `errorMessage`,
`items`, `lastSyncLabel`) e métodos assíncronos. A navegação e diálogos são
responsabilidade exclusiva da camada de apresentação.

**Repository → centraliza a escolha remoto/local.**  
`TodoRepositoryImpl` é o único ponto que decide "buscar na API e gravar
lastSync localmente". Outras estratégias (cache offline, TTL) seriam
implementadas aqui sem tocar o ViewModel ou a UI.

**ViewModel → depende da abstração, não da implementação.**  
`TodoViewModel` recebe um `TodoRepository` (abstract) pelo construtor,
permitindo injeção de um fake/mock em testes sem alterar o código de produção.

---

## Onde ficou a validação?

A validação está dividida em **duas camadas**, cada uma com sua responsabilidade:

**`TodoViewModel` — validação de regra de negócio/UI**
```dart
Future<void> addTodo(String title) async {
  if (title.trim().isEmpty) {
    errorMessage = 'Título não pode ser vazio.';
    notifyListeners();
    return;
  }
  ...
}
```
O ViewModel valida a entrada antes de chamar o repositório. Isso é correto porque a regra "título não pode ser vazio" é uma regra de negócio, não uma restrição de infraestrutura. O ViewModel conhece as regras do domínio mas não conhece a UI — ele apenas seta `errorMessage` e a página decide como exibir.

**`TodoRemoteDataSource` — validação de resposta HTTP**
```dart
if (res.statusCode < 200 || res.statusCode >= 300) {
  throw Exception('HTTP ${res.statusCode}');
}
```
A datasource valida se a resposta da API foi bem-sucedida. Erros de rede sobem como exceções, são capturados pelo ViewModel e convertidos em `errorMessage` para a UI.

Resumindo o fluxo de validação:
```
UI (entrada do usuário)
  → ViewModel (regra de negócio: título não vazio)
    → DataSource (regra de infra: HTTP 2xx)
      → ViewModel captura exceções → errorMessage
        → UI exibe a mensagem
```

---

## Onde ficou o parsing JSON?

O parsing JSON está exclusivamente em `data/models/todo_model.dart`, no factory `fromJson`:

```dart
// features/todos/data/models/todo_model.dart
factory TodoModel.fromJson(Map<String, dynamic> json) {
  return TodoModel(
    id: (json['id'] as num).toInt(),
    title: (json['title'] ?? '').toString(),
    completed: (json['completed'] ?? false) as bool,
  );
}
```

Essa é a camada correta porque:

- **`TodoModel`** é um DTO (Data Transfer Object) — sua razão de existir é justamente saber serializar e desserializar JSON.
- **A entidade `Todo`** (domain) não sabe nada de JSON; ela é pura Dart, sem dependência de formato de transporte.
- **`TodoRemoteDataSource`** usa `jsonDecode` para transformar o `String` da resposta HTTP em `Map`, e delega o mapeamento de campos ao `TodoModel.fromJson`.
- **`TodoRepositoryImpl`** converte `TodoModel` → `Todo` (entidade), isolando o domínio de qualquer detalhe de serialização.

Fluxo completo do parsing:
```
HTTP response (String JSON)
  → jsonDecode()                        ← TodoRemoteDataSource
    → TodoModel.fromJson(map)           ← data/models/todo_model.dart
      → Todo(id, title, completed)      ← TodoRepositoryImpl (converte DTO → entidade)
        → TodoViewModel recebe List<Todo> (sem rastro de JSON)
```

---

## Problemas encontrados no projeto original e como foram corrigidos

| Arquivo original | Problema | Solução |
|-----------------|---------|---------|
| `lib/screens/todo_local_datasource.dart` | DataSource dentro da pasta de telas | Movido para `data/datasources/` |
| `lib/utils/todo_remote_datasource.dart` | DataSource dentro de "utils" | Movido para `data/datasources/` |
| `lib/widgets/todo_model.dart` | Model DTO dentro de "widgets" | Movido para `data/models/` |
| `lib/services/todo_repository.dart` | Contrato de repo em "services" | Movido para `domain/repositories/` |
| `lib/models/todo.dart` | Entidade na raiz de models | Movido para `domain/entities/` |
| `lib/screens/app_errors.dart` | Erro em pasta de telas | Movido para `core/errors/` |
| `lib/viewmodels/todo_viewmodel.dart` | Instanciava `TodoRepositoryImpl` direto | Agora injeta `TodoRepository` (abstract) |
| `lib/ui/app_root.dart` | Pasta "ui" genérica | Movido para `app/` (configuração global) |
