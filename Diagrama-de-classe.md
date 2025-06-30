![image](https://github.com/user-attachments/assets/ff5056f2-fd76-453b-8329-7e75993ba7db)

# Visão Geral das Classes

## `Usuario` 

**Propósito:**  
Define a estrutura e o comportamento básico para todos os tipos de usuários no sistema. Contém atributos comuns como `ID`, `nome`, `email` e `senha`, além de métodos para `fazerDenuncia` e `visualizarMapa`.

**Relacionamentos:**  
Pode ter uma lista de `Denuncias` associadas.

---

## `Cidadao`

**Propósito:**  
Representa um usuário comum que pode interagir com o sistema para criar e acompanhar suas próprias denúncias.

**Funcionalidades:**  
Inclui métodos para `criarConta` e `acompanharDenuncias`.

**Herança:**  
Estende a classe `Usuario`.

---

## `Administrador`

**Propósito:**  
Representa um usuário com privilégios elevados, responsável pela moderação de denúncias e pelo acesso a funcionalidades de gestão.

**Funcionalidades:**  
Permite `acessarPainel`, `moderarDenuncia` e `visualizarEstatisticas`. Possui um atributo `nivelAcesso`.

**Herança:**  
Estende a classe `Usuario`.

---

## `Localizacao`

**Propósito:**  
Armazena informações geográficas detalhadas de um local, como `latitude`, `longitude`, `endereço` e `bairro`.

**Relacionamentos:**  
É um componente essencial de uma `Denuncia`.

---

## `TipoDeCrime`

**Propósito:**  
Categoriza os diferentes tipos de infrações ou crimes que podem ser denunciados, com atributos como `ID`, `nome` e `categoria`.

**Relacionamentos:**  
É um componente essencial de uma `Denuncia`.

---

## `Denuncia`

**Propósito:**  
Representa uma denúncia individual, contendo detalhes como `descrição`, `data/hora` e seu `Status` atual.

**Funcionalidades:**  
Inclui métodos para `registrar` e `validar`.

**Relacionamentos:**  
Possui composição com `Localizacao` e `TipoDeCrime`, e associação com `Usuario` (autor) e `Administrador` (moderador).

---

## `Mapa`

**Propósito:**  
Gerencia a funcionalidade de visualização de denúncias em um mapa, permitindo a exibição e análise geográfica dos incidentes.

**Funcionalidades:**  
Permite `exibirDenuncias` e `gerarMapaDeCalor`.

**Relacionamentos:**  
Utiliza uma lista de `Denuncias` para exibição.

---

## `Estatistica`

**Propósito:**  
Oferece funcionalidades para gerar relatórios e dados consolidados sobre as denúncias, auxiliando na análise de tendências e padrões.

**Funcionalidades:**  
Inclui métodos para `gerarPorPeriodo` e `gerarConsolidado`.

---

## `PainelAdmin`

**Propósito:**  
Serve como a interface administrativa para os `Administradores`, permitindo a gestão de denúncias pendentes e o acesso a outras ferramentas de moderação.

**Funcionalidades:**  
Permite `visualizarDenunciasPendentes` e `gerenciarConteudo`.

**Relacionamentos:**  
Utiliza listas de `Denuncias` e objetos `Estatistica`.
