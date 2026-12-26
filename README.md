# Homebrew Tap — `fabiocostagomes/homebrew-tap`

Fórmula oficial do [`nifrs`](https://github.com/fabiocostagomes/nifrs) para **macOS** (Apple Silicon & Intel) e **Linux** (`x86_64` & `arm64`).

## Instalação

```bash
brew install fabiocostagomes/tap/nifrs
```

Ou em dois passos:

```bash
brew tap fabiocostagomes/tap
brew install nifrs
```

Depois descarrega o snapshot oficial de dados abertos:

```bash
nifrs update        # snapshot compacto (~259 MB zstd)
nifrs update --full # histórico completo 2007–2026 (~485 MB zstd)
```

## Atualização

```bash
brew update && brew upgrade nifrs
```
