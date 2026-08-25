## Especificação da Task

A atividade consiste em implementar a persistência local das senhas da aplicação **PlainText**, utilizando **Room** para gerenciamento do banco de dados e **Hilt** para injeção de dependências.

A tabela deve ser denominada `passwords` e armazenar as seguintes informações:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `id` | Int | Identificador |
| `name` | String | Nome do serviço |
| `login` | String | Login armazenado |
| `password` | String | Senha armazenada |
| `notes` | String? | Campo opcional |

A atividade também contempla a integração do banco com o `ListViewModel` e com a navegação para a tela de listagem.

---

## Descrição da Implementação

A persistência foi organizada em diferentes camadas, separando a representação dos dados, as operações do banco e o acesso realizado pelos ViewModels.

### 1. Entidade Password

A entidade `Password` representa a tabela `passwords` no banco de dados Room.

```kotlin
@Entity(
    tableName = "passwords"
)
@Immutable
data class Password(
    @PrimaryKey
    @ColumnInfo(name = "id")
    val id: Int,

    @ColumnInfo(name = "name")
    val name: String,

    @ColumnInfo(name = "login")
    val login: String,

    @ColumnInfo(name = "password")
    val password: String,

    @ColumnInfo(name = "notes")
    val notes: String? = null
)
````

O campo `notes` foi definido como opcional através de:

```kotlin
val notes: String? = null
```

---

### 2. PasswordInfo

A estrutura `PasswordInfo` é utilizada pela camada de interface para transportar as informações das senhas.

```kotlin
@Serializable
@Parcelize
data class PasswordInfo(
    val id: Int,
    val name: String,
    val login: String,
    val password: String,
    val notes: String? = null
) : Parcelable
```

Foi mantida uma estrutura compatível com a entidade `Password`, permitindo converter os dados entre a interface e o banco.

---

## PasswordDao

O `PasswordDao` concentra as operações relacionadas à tabela `passwords`.

Além das operações básicas disponibilizadas pelo `BaseDao`, como inserção, atualização e remoção, foram adicionadas consultas específicas.

```kotlin
@Dao
abstract class PasswordDao : BaseDao<Password> {

    @Query("SELECT * FROM passwords")
    abstract fun getList(): Flow<List<Password>>

    @Query("SELECT * FROM passwords WHERE id = :id LIMIT 1")
    abstract fun get(id: Int): Password?

    @Query("SELECT COUNT(*) = 0 FROM passwords")
    abstract fun isEmpty(): Flow<Boolean>
}
```

O DAO permite obter a lista completa de senhas, buscar um registro pelo identificador e verificar se a tabela está vazia.

---

## PasswordDBStore

Foi criada a interface `PasswordDBStore` como uma camada intermediária entre o banco de dados e os ViewModels.

```kotlin
interface PasswordDBStore {
    fun getList(): Flow<List<Password>>

    suspend fun add(password: Password): Long

    suspend fun update(password: Password)

    fun get(id: Int): Password?

    suspend fun save(passwordInfo: PasswordInfo)

    suspend fun isEmpty(): Flow<Boolean>
}
```

A implementação local recebe o `PasswordDao` como dependência:

```kotlin
class LocalPasswordDBStore(
    private val passwordDao: PasswordDao
) : PasswordDBStore
```

A leitura dos registros é realizada através de:

```kotlin
override fun getList(): Flow<List<Password>> {
    return passwordDao.getList()
}
```

A inclusão de uma senha utiliza:

```kotlin
override suspend fun add(password: Password): Long {
    return passwordDao.insert(password)
}
```

Para salvar um objeto recebido pela interface, o `PasswordInfo` é convertido para uma entidade `Password`.

```kotlin
override suspend fun save(passwordInfo: PasswordInfo) {
    val password = Password(
        id = passwordInfo.id,
        name = passwordInfo.name,
        login = passwordInfo.login,
        password = passwordInfo.password,
        notes = passwordInfo.notes
    )

    passwordDao.insert(password)
}
```

---

## PlainTextDatabase

A entidade `Password` foi registrada no banco principal da aplicação.

```kotlin
@Database(
    entities = [Password::class],
    version = 1,
    exportSchema = false
)
abstract class PlainTextDatabase : RoomDatabase() {

    abstract fun passwordDao(): PasswordDao
}
```

Dessa forma, o Room reconhece a tabela `passwords` e disponibiliza o acesso ao `PasswordDao`.

---

## Configuração do Hilt

O Hilt foi utilizado para disponibilizar o banco de dados e suas dependências para as demais camadas da aplicação.

### Banco de Dados

```kotlin
@Provides
@Singleton
fun provideDatabase(
    @ApplicationContext context: Context
): PlainTextDatabase {
    return Room.databaseBuilder(
        context,
        PlainTextDatabase::class.java,
        "plaintext.db"
    ).build()
}
```

### PasswordDao

```kotlin
@Provides
@Singleton
fun providePasswordDao(
    database: PlainTextDatabase
): PasswordDao {
    return database.passwordDao()
}
```

### PasswordDBStore

```kotlin
@Provides
@Singleton
fun providePasswordDBStore(
    passwordDao: PasswordDao
): PasswordDBStore {
    return LocalPasswordDBStore(passwordDao)
}
```

O fluxo das dependências ficou organizado da seguinte forma:

```text
PlainTextDatabase
        ↓
   PasswordDao
        ↓
LocalPasswordDBStore
        ↓
 PasswordDBStore
```

---

# 6.1 - List ViewModel

## Especificação da Task

A atividade consiste em completar o `ListViewModel`, adicionando o `PasswordDBStore` como dependência e utilizando os dados armazenados no banco para atualizar o estado da tela de listagem.

---

## Descrição da Implementação

O `PasswordDBStore` foi adicionado ao construtor do `ListViewModel` utilizando a injeção de dependências do Hilt.

```kotlin
@HiltViewModel
open class ListViewModel @Inject constructor(
    private val passwordDBStore: PasswordDBStore
) : ViewModel()
```

O estado da tela é armazenado em `listViewState`.

```kotlin
var listViewState by mutableStateOf(
    ListViewState(
        passwordList = emptyList()
    )
)
    private set
```

---

### Coleta dos Dados

No bloco `init`, o ViewModel coleta o `Flow` disponibilizado pelo banco.

```kotlin
init {
    viewModelScope.launch {
        passwordDBStore.getList().collect { passwords ->

            val passwordInfoList = passwords.map { password ->
                PasswordInfo(
                    id = password.id,
                    name = password.name,
                    login = password.login,
                    password = password.password,
                    notes = password.notes
                )
            }

            listViewState = listViewState.copy(
                passwordList = passwordInfoList,
                isCollected = true
            )
        }
    }
}
```

Os registros retornados pelo banco são do tipo:

```kotlin
List<Password>
```

e são convertidos para:

```kotlin
List<PasswordInfo>
```

antes de serem enviados para o estado utilizado pela interface.

---

### Salvamento de Senhas

Também foi disponibilizada uma função para salvar registros através do `PasswordDBStore`.

```kotlin
fun savePassword(password: PasswordInfo) {
    viewModelScope.launch {
        passwordDBStore.save(password)
    }
}
```

O fluxo de leitura dos dados ficou organizado da seguinte maneira:

```text
Tabela passwords
       ↓
   PasswordDao
       ↓
PasswordDBStore
       ↓
Flow<List<Password>>
       ↓
 ListViewModel
       ↓
List<PasswordInfo>
       ↓
 listViewState
       ↓
    ListView
```

---

# 6.2 - List Navegação

## Especificação da Task

A atividade consiste em integrar a tela de lista ao sistema de navegação da aplicação.

Para isso, foi necessário adicionar o destino `List` à estrutura `Screen`, criar uma função para acessar esse destino e registrar a tela no `NavHost`.

---

## Destino List

O destino responsável pela tela de listagem foi adicionado à estrutura `Screen`.

```kotlin
@Serializable
object List
```

O objeto `List` representa a tela dentro do sistema de navegação utilizado pela aplicação.

---

## Função de Navegação no AppState

Foi adicionada ao `JetcasterAppState` uma função responsável por navegar até a tela de lista.

```kotlin
fun navigateToList() {
    navController.navigate(Screen.List)
}
```

Essa função centraliza a navegação e evita manipular diretamente o `NavController` dentro da interface.

---

## Registro no NavHost

A tela também foi registrada no `NavHost`.

```kotlin
composable<Screen.List> {
    ListView(
        navigateToAdd = {},
        navigateToEdit = {}
    )
}
```

Quando o destino `Screen.List` é acionado, o `NavHost` apresenta o componente `ListView`.

Na tela de login, a função também é enviada através de:

```kotlin
navigateToList = appState::navigateToList
```

Dessa forma, após uma autenticação válida, o usuário pode ser direcionado para a lista de senhas.

---

## Fluxo da Navegação

```text
Login
  ↓
Credenciais válidas
  ↓
navigateToList()
  ↓
JetcasterAppState
  ↓
Screen.List
  ↓
NavHost
  ↓
ListView
```

---

# Estrutura Completa

A integração entre o banco de dados, o `ListViewModel` e a navegação pode ser representada da seguinte forma:

```text
                Room
                  ↓
          PlainTextDatabase
                  ↓
             PasswordDao
                  ↓
        LocalPasswordDBStore
                  ↓
          PasswordDBStore
                  ↓
           ListViewModel
                  ↓
          ListViewState
                  ↓
              ListView
                  ↑
                  │
             Screen.List
                  ↑
                  │
        navigateToList()
                  ↑
                  │
                Login
```

---



## Conformidade com a Especificação

| Requisito                                | Status         |
| ---------------------------------------- | -------------- |
| Tabela `passwords`                       | ✅ Implementado |
| Campo `id: Int`                          | ✅ Implementado |
| Campo `name: String`                     | ✅ Implementado |
| Campo `login: String`                    | ✅ Implementado |
| Campo `password: String`                 | ✅ Implementado |
| Campo `notes: String? = null`            | ✅ Implementado |
| Criação da entidade `Password`           | ✅ Implementado |
| Criação do `PasswordDao`                 | ✅ Implementado |
| Criação do `PasswordDBStore`             | ✅ Implementado |
| Implementação do `LocalPasswordDBStore`  | ✅ Implementado |
| Registro de `Password` no Room           | ✅ Implementado |
| Disponibilização do `PasswordDao`        | ✅ Implementado |
| Configuração das dependências com Hilt   | ✅ Implementado |
| `PasswordDBStore` no `ListViewModel`     | ✅ Implementado |
| Coleta de `getList()`                    | ✅ Implementado |
| Conversão para `PasswordInfo`            | ✅ Implementado |
| Atualização de `listViewState`           | ✅ Implementado |
| Função de salvamento através do Store    | ✅ Implementado |
| Destino `Screen.List`                    | ✅ Implementado |
| Função `navigateToList()`                | ✅ Implementado |
| Registro no `NavHost`                    | ✅ Implementado |
| Navegação para a lista após autenticação | ✅ Implementado |

```
```
