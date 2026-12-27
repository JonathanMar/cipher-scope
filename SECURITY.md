# Política de segurança

## Versões com suporte

| Versão | Suporte |
|---|---|
| 1.x (`main`) | sim |

## Como relatar uma vulnerabilidade

**Não abra uma issue pública.** Use o relato privado do GitHub:
[**Security → Report a vulnerability**](https://github.com/JonathanMar/cipher-scope/security/advisories/new).

Inclua o que for possível: o endpoint ou o arquivo afetado, os passos para reproduzir, o impacto e uma sugestão de
correção. A resposta inicial vem em até 7 dias. Pedimos que a falha não seja divulgada antes da correção.

## Uso pretendido

O Cipher Scope é um projeto **acadêmico de Computação Paralela**. Destina-se exclusivamente a testes de segurança
autorizados, CTFs, recuperação de senhas próprias e fins educacionais. O uso não autorizado contra sistemas de
terceiros é ilegal e antiético.

## O que está no escopo (da ferramenta em si)

- O servidor HTTP e a API REST (`/api/*`), em especial o processamento de entradas não confiáveis: arquivos enviados
  (`Login Data` do Chrome), wordlists e parâmetros de ataque.
- O protocolo TCP entre master e workers no modo distribuído.
- Path traversal, injeção de comando e consumo excessivo de recursos a partir dessas entradas.

## Boas práticas de quem roda

- Por padrão o dashboard escuta localmente. Só use `-addr 0.0.0.0:...` numa rede que você controla; a API **não tem
  autenticação** e qualquer pessoa que alcance a porta usa a ferramenta.
- Não exponha a porta à internet.
- Rode apenas sobre dados e sistemas que você está autorizado a testar.
