# Como contribuir

Obrigado pelo interesse! Correções, novos modos de ataque, melhorias no dashboard e documentação são bem-vindos.

Ao participar, você concorda com o [Código de Conduta](CODE_OF_CONDUCT.md). Lembre que o Cipher Scope é para
**uso autorizado apenas** (veja o [SECURITY.md](SECURITY.md) e o aviso legal do README).

## Por onde começar

- **Achou um erro?** Abra uma issue com os passos para reproduzir, o sistema operacional, a versão do Go e os logs.
- **Vulnerabilidade?** Não abra issue pública: siga o [SECURITY.md](SECURITY.md).

## Ambiente de desenvolvimento

Precisa do **Go 1.22+**. O dashboard é embutido no binário (`embed`), então não há passo de build de frontend.

```bash
git clone https://github.com/JonathanMar/cipher-scope.git
cd cipher-scope
go run .                      # sobe o dashboard em http://localhost:8080
go build -o cipher-scope .    # binário nativo
```

## Testes

```bash
go test ./...     # 38 testes
go vet ./...
```

A CI (`.github/workflows/go.yml`) roda `build` e `vet` (incluindo a compilação ARM64) a cada push e pull request.

## Branches e commits

- Crie uma branch a partir da `main`: `fix/...`, `feat/...` ou `docs/...`.
- Mensagens no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), em português.
- Um pull request por assunto.
