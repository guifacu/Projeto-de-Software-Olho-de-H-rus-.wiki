<img width="1171" height="645" alt="Diagrama" src="https://github.com/user-attachments/assets/7bb9b615-c927-4b67-a805-5380224a6146" />

### **Classe: `Usuario`**

* **Descrição:** Representa um usuário registrado no sistema. Contém informações básicas de login e funcionalidades relacionadas à conta.
* **Por que existe?** Essencial para identificar e autenticar indivíduos que interagem com o sistema, permitindo que eles realizem ações como registrar denúncias e gerenciar seus perfis.
* **Relações e Porquê (Resumido):**
    * **Com `Perfil` (1:1):** Separa dados de login de dados pessoais; um `Usuario` possui um `Perfil`.
    * **Com `Denuncia` (1:0..*):** Rastreia quem registrou as denúncias; um `Usuario` pode fazer várias `Denuncia`s.

### **Classe: `Perfil`**

* **Descrição:** Armazena os dados pessoais de um usuário, como telefone, data de nascimento, nome, CPF e gênero. Inclui métodos para validação de CPF e atualização de telefone.
* **Por que existe?** Complementa a classe `Usuario` ao fornecer um local para armazenar detalhes pessoais que não são diretamente relacionados à autenticação, mantendo o `Usuario` mais leve e focado.
* **Relações e Porquê (Resumido):**
    * **Com `Usuario` (1:1):** Cada `Usuario` tem um `Perfil` com seus dados pessoais.

### **Classe: `Denuncia`**

* **Descrição:** Representa uma denúncia de crime feita no sistema. Contém detalhes como descrição, data, hora, tipo de crime e uma lista de mídias anexadas.
* **Por que existe?** É a entidade central do sistema, cujo propósito principal é registrar e gerenciar as informações sobre os crimes denunciados.
* **Relações e Porquê (Resumido):**
    * **Com `Usuario` (0..*:1):** Uma `Denuncia` é feita por um `Usuario` (pode ser anônima).
    * **Com `TipoDeCrime` (1:1):** Classifica a `Denuncia` por seu `TipoDeCrime`.
    * **Com `Endereco` (1:0..1):** Indica o local da `Denuncia` (opcional).
    * **Com `Midia` (0..*:1):** Anexa evidências multimídia à `Denuncia`.

### **Classe: `TipoDeCrime`**

* **Descrição:** Define os diferentes tipos de crimes que podem ser denunciados, identificados por um nome.
* **Por que existe?** Fornece uma categorização padronizada para as denúncias, o que é crucial para a análise estatística, relatórios e para direcionar as denúncias às autoridades competentes.
* **Relações e Porquê (Resumido):**
    * **Com `Denuncia` (0..*:1):** Várias `Denuncia`s podem ser do mesmo `TipoDeCrime`.

### **Classe: `Endereco`**

* **Descrição:** Armazena informações detalhadas de um endereço, incluindo município, bairro, rua, complemento, latitude e longitude.
* **Por que existe?** Permite a geolocalização dos eventos criminais, o que é vital para o mapeamento de crimes, análise de pontos críticos e direcionamento de recursos policiais.
* **Relações e Porquê (Resumido):**
    * **Com `Denuncia` (0..*:0..1):** Várias `Denuncia`s podem ocorrer no mesmo `Endereco`.

### **Classe: `Midia`**

* **Descrição:** Representa um arquivo de mídia (imagem, vídeo, áudio) anexado a uma denúncia, com informações sobre o tipo, data de upload e dados do arquivo.
* **Por que existe?** Permite que os usuários adicionem evidências multimídia às suas denúncias, o que pode ser crucial para a investigação e validação dos fatos.
* **Relações e Porquê (Resumido):**
    * **Com `Denuncia` (0..*:1):** Uma `Midia` pertence a uma `Denuncia` específica.

### **Enumeração: `Gravidade`**

* **Descrição:** Define um conjunto fixo de níveis de gravidade para um crime: Baixa, Média, Alta, Urgente.
* **Por que existe?** Padroniza a classificação da seriedade de um crime, o que é fundamental para priorizar denúncias e alocar recursos de forma eficaz.
* **Relações e Porquê (Resumido):**
    * Não possui relações diretas no diagrama, mas seria usada como um atributo em classes como `TipoDeCrime` ou `Denuncia` para indicar sua seriedade.