# Compasso

Aplicativo de repertórios musicais com Supabase Auth, biblioteca privada, repertórios por blocos, transposição de cifras e compartilhamento de leitura com a banda.

## Estado da instalação

Banco configurado no projeto Central-SELIC com tabelas `compasso_libraries` e `compasso_shares`, RLS e função `compasso_save` com controle de versão. Testes de isolamento de dono, leitor e terceiro passaram em transação revertida.

A interface e a publicação estão em preparação. Este repositório não contém repertórios pessoais, senhas nem chaves administrativas.
