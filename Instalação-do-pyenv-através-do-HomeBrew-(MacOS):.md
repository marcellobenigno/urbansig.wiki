## Instalação do pyenv através do HomeBrew (MacOS):

Primeiramente, basta utilizar o seguinte comando:

```
brew install pyenv
```

Você pode testar sua instalação com o seguinte comando:

```
pyenv --version
```

## Instalando versões do Python

Para instalar uma nova versão do Python use o comando `install` juntamente da **versão** que você quer instalar. Por exemplo:

```
pyenv install 3.10.0
```

Para desinstalar, basta fazer o mesmo, trocando pelo comando uninstall. Por exemplo:

```
pyenv uninstall 3.10.0
```

Por fim, você pode checar a lista de versões instaladas com o comando versions. Assim:

```
pyenv versions
```

### Setando uma versão como principal

```
pyenv global 3.10.0
```






