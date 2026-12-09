# Simulação de Enumeração e Ataque de Força Bruta com Enum4linux e Medusa

* **Formação:** Bootcamp Santander / DIO — Cibersegurança: Do Zero à Prática
* **Módulo:** Pentest e Análise de Vulnerabilidades
* **Desafio:** Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

> **Aviso Legal:** Todas as técnicas e ferramentas documentadas neste repositório foram executadas exclusivamente em um ambiente virtualizado, isolado e controlado para fins estritamente educacionais.

---

## 1. Visão Geral

Durante o módulo de Pentest e Análise de Vulnerabilidades, foram abordados os conceitos teóricos e práticos de ataques baseados em credenciais, especificamente **Brute-Force** (força bruta tradicional) e **Password Spraying** (pulverização de senhas comuns contra múltiplos usuários).

Em vez de utilizar listas estáticas pré-definidas para acelerar o laboratório, este projeto aplica uma abordagem mais próxima de um cenário real de teste de intrusão: **enumerar usuários ativos diretamente no alvo** por meio de falhas de configuração no serviço SMB e, posteriormente, automatizar a tentativa de autenticação cruzando essas contas descobertas.

---

## 2. Ambiente de Laboratório

| Função | Sistema / Plataforma | Endereço IP (Rede Host-Only) |
| :--- | :--- | :--- |
| **Máquina Atacante** | Kali Linux | `192.168.56.x` |
| **Alvo Vulnerável** | Metasploitable 2 | `192.168.56.101` |

---

## 3. Metodologia e Execução

### Fase 1: Enumeração de Usuários via SMB (`enum4linux`)

Para mapear serviços expostos e consultar usuários válidos no sistema sem a necessidade de autenticação prévia (*Null Session*), foi executado o script `enum4linux`:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

* **`-a`**: Executa um conjunto abrangente de verificações automatizadas (usuários, grupos, compartilhamentos de rede e políticas de senha).
* **`| tee enum4_output.txt`**: Exibe a saída em tempo real no terminal enquanto salva uma cópia integral dos logs para análise posterior.

> 📄 **Evidência completa:** [enum4_output.txt](./enum4_output.txt)

Para inspecionar o relatório gerado sem poluição visual causada pelos códigos de formatação de cores do terminal:

```bash
less -R enum4_output.txt
```

* **`-R`**: Instrui o paginador `less` a interpretar corretamente os caracteres de escape ANSI, evitando avisos de arquivo binário.

---

### Fase 2: Tratamento de Dados e Geração de Wordlist

A partir do relatório bruto coletado na etapa anterior, os nomes das contas de usuários foram filtrados, higienizados e consolidados em uma wordlist customizada (`usuarios_alvo.txt`) utilizando encadeamento de comandos (*pipes*):

```bash
grep "user:\[" enum4_output.txt | cut -s -d "[" -f 2 | cut -d "]" -f 1 | sort -u > usuarios_alvo.txt
```

* **`grep "user:\["`**: Filtra apenas as linhas correspondentes à enumeração de contas de usuários.
* **`cut -s -d "[" -f 2 | cut -d "]" -f 1`**: Isola o conteúdo delimitado entre colchetes (`[ ]`), extraindo exclusivamente o identificador de login.
* **`sort -u`**: Ordena alfabeticamente e remove entradas duplicadas.

> 📄 **Wordlist gerada:** [usuarios_alvo.txt](./usuarios_alvo.txt)

#### Estratégia de Senhas

Embora o Kali Linux disponha de wordlists extensas (como a `/usr/share/wordlists/rockyou.txt`), optou-se por testar uma hipótese recorrente em ambientes legados ou mal configurados: **credenciais idênticas ao nome de usuário** (`usuário == senha`). Para isso, o arquivo `usuarios_alvo.txt` foi utilizado simultaneamente como lista de logins e de senhas.

---

### Fase 3: Ataque de Força Bruta Paralela (`medusa`)

Com a wordlist de contas reais em mãos, utilizou-se o **Medusa** — ferramenta modular voltada para auditoria de autenticação em paralelo — contra o serviço SMB (`smbnt`) do alvo:

```bash
medusa -h 192.168.56.101 -U usuarios_alvo.txt -P usuarios_alvo.txt -M smbnt -t 6
```

* **`-h 192.168.56.101`**: Define o endereço IP do *host* alvo.
* **`-U usuarios_alvo.txt`**: Especifica a lista de usuários (*User list*) extraída via `enum4linux`.
* **`-P usuarios_alvo.txt`**: Especifica a lista de senhas (*Password list*) testada contra cada usuário.
* **`-M smbnt`**: Seleciona o módulo de autenticação referente ao protocolo SMB/Samba.
* **`-t 6`**: Define o número de *threads* (conexões simultâneas em paralelo) para otimizar o tempo de execução.

---

## 4. Resultados Obtidos

O ataque identificou com êxito dois pares de credenciais válidas com permissão de acesso administrativo ao compartilhamento `ADMIN$`:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: user Password: user [SUCCESS (ADMIN$ - Access Allowed)]
```

* **Credencial 1:** `msfadmin` : `msfadmin`
* **Credencial 2:** `user` : `user`

![Resultado do ataque com Medusa](./print_medusa.png)

---

### Fase 4: Pós-Exploração e Prova de Conceito (PoC)

Para validar o impacto real das credenciais obtidas e comprovar o acesso de leitura e escrita no compartilhamento de rede do alvo, realizou-se a conexão via cliente SMB (`smbclient`) no diretório compartilhado `/tmp`:

1. **Criação de um arquivo de evidência na máquina atacante (Kali Linux):**

   ```bash
   echo "Evidencia Pentest SMB" > prova_smb.txt
   ```

2. **Upload do arquivo para o servidor alvo (`Metasploitable 2`) e listagem remota:**

   ```bash
   smbclient //192.168.56.101/tmp -U msfadmin%msfadmin -c "put prova_smb.txt; ls"
   ```

   * **`//192.168.56.101/tmp`**: Caminho de rede UNC apontando para o compartilhamento `/tmp` do servidor Samba.
   * **`-U msfadmin%msfadmin`**: Autentica utilizando o par de credenciais descoberto na fase de força bruta.
   * **`-c "put prova_smb.txt; ls"`**: Executa em sequência o envio (*upload*) do arquivo local para o servidor remoto e lista o conteúdo do diretório para confirmar a gravação.

3. **Validação no sistema de arquivos do alvo:**
   A inspeção direta no diretório `/tmp` do Metasploitable 2 confirmou a presença física e a integridade do arquivo transferido (`prova_smb.txt`), demonstrando a possibilidade de escrita arbitrária de arquivos no servidor comprometido.

![Prova de conceito no Metasploitable 2](./print_poc.png)

---

## 5. Conclusão e Mitigação

A prática demonstrou como a combinação entre **enumeração de informações** (`enum4linux`) e **automação de testes de autenticação** (`medusa`) permite comprometer serviços expostos sem a necessidade de listas de senhas massivas, explorando apenas falhas de higiene de credenciais e permissões anônimas.

**Recomendações de mitigação para ambientes de produção:**

1. Desabilitar sessões anônimas (*Null Sessions*) e restringir consultas RPC/SMB apenas a usuários autenticados.
2. Aplicar políticas rigorosas de complexidade de senhas, impedindo o uso de credenciais triviais ou idênticas ao nome de usuário.
3. Implementar mecanismos de bloqueio temporário de conta (*Account Lockout*) e monitoramento de tentativas falhas consecutivas (IDS/IPS ou Fail2Ban).
