# Desafio-Santander-e-DIO-ransonware-e-Keylogger-
Entendimento do uso das ferramentas de ataque e defesa 

🛡️ Malware Analysis PoC: Ransomware & Keylogger
> ⚠️ AVISO LEGAL E ISENÇÃO DE RESPONSABILIDADE
> Este repositório foi criado estritamente para fins educacionais e de pesquisa acadêmica. O código e as informações aqui contidas demonstram o funcionamento técnico de malwares em um ambiente controlado e isolado.
> O autor não se responsabiliza por qualquer uso indevido das informações ou código fornecidos. O uso dessas ferramentas para atacar alvos sem consentimento prévio e explícito é ilegal e antiético. Não execute este código em máquinas de produção.
> 
📋 Sobre o Projeto
Este projeto consiste em uma Prova de Conceito (PoC) desenvolvida para analisar o comportamento de duas das ameaças mais comuns à segurança da informação: Ransomware e Keyloggers. O objetivo é compreender os vetores de ataque para desenvolver e implementar medidas de defesa (Mitigation & Hardening) mais eficazes.
Escopo do Estudo
 * Simulação de Ransomware: Demonstração do processo de criptografia de arquivos locais utilizando algoritmos simétricos.
 * Simulação de Keylogger: Demonstração da captura de keystrokes e exfiltração de dados simulada.
 * Defesa e Mitigação: Análise de como ferramentas de EDR e Antivírus detectam essas ameaças e como prevenir a execução.
💻 Ambiente de Testes (Lab)
Para garantir a segurança, todos os testes foram realizados em um ambiente "Sandbox":
 * Virtualização: Oracle VirtualBox / VMware Workstation.
 * Sistema Operacional Alvo: Windows 10 (Sem atualizações recentes para fins de teste de vulnerabilidade) ou Linux Ubuntu.
 * Rede: Configuração "Host-only" ou "Internal Network" (Sem acesso à internet externa para evitar propagação).
🛠️ Funcionamento Técnico
1. Ransomware (PoC)
O script simula o comportamento de um ransomware real, mas de forma reversível (a chave de descriptografia é salva localmente para fins de teste).
 * Algoritmo: Utiliza AES-256 (ou Fernet/Salsa20) para criptografar arquivos com extensões específicas (.txt, .docx, .jpg).
 * Fluxo:
   * Varredura de diretórios alvo.
   * Geração de chave criptográfica.
   * Criptografia e renomeação dos arquivos.
   * Exibição de mensagem de "resgate" (simulada).
2. Keylogger (PoC)
O script demonstra como malwares monitoram entradas do usuário.
 * Mecanismo: Utiliza hooks de sistema (API do Windows ou bibliotecas como pynput em Python) para interceptar eventos de teclado.
 * Fluxo:
   * Execução em segundo plano (background).
   * Interceptação de cada tecla pressionada.
   * Armazenamento em arquivo de log local (ou envio simulado via socket).
🛡️ Medidas de Defesa e Mitigação
Esta é a parte mais importante do estudo. Abaixo estão as contramedidas para as ameaças simuladas.
Contra Ransomware
| Medida | Descrição |
|---|---|
| Backup 3-2-1 | Mantenha 3 cópias dos dados, em 2 mídias diferentes, com 1 cópia off-site (fora da rede/nuvem imutável). |
| EDR/XDR | Soluções de Endpoint Detection and Response baseadas em comportamento (heurística) para detectar criptografia em massa. |
| Princípio do Menor Privilégio | Usuários comuns não devem ter permissão de escrita em pastas críticas do sistema ou de rede. |
| Filtro de Extensões | Bloquear execução de arquivos .exe, .vbs, .scr vindos de e-mail. |
Contra Keyloggers
| Medida | Descrição |
|---|---|
| Teclados Virtuais | Utilizar teclados virtuais para inserir senhas bancárias ou dados sensíveis. |
| MFA (Autenticação Multifator) | Mesmo que a senha seja capturada, o atacante não terá o token 2FA (SMS/App/Hardware). |
| Anti-Keylogging Software | Ferramentas que criptografam a comunicação entre o teclado e o sistema operacional. |
| Monitoramento de Processos | Verificar regularmente processos suspeitos consumindo recursos em segundo plano. |
