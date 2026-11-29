# Criar a imagem do firmware 1.10

Depois de integrar a versão 1.10 no ramo `main`, confirme que o repositório
que vai servir as atualizações já tem o commit aprovado nesse ramo. Num
computador Debian ou Ubuntu x86_64 com binfmt e qemu-user-static configurados
para executar binários ARM64, corra:

```sh
sudo REPO_REF=main ./build_image.sh
```

Use `REPO_URL` se as atualizações forem servidas por outro repositório.
O script guarda um clone Git superficial de um único ramo, com o refspec
desse ramo, e grava o nome do ramo em `.update-channel`. A verificação
final confirma que o ramo ativo coincide com o canal gravado. O atualizador
aceita `main` e `release/*`. A imagem comprimida e a soma de verificação
ficam em `dist/` por omissão.

Para um ensaio com uma cópia local, defina apenas `LOCAL_REPO`. Essa
imagem fica sem metadados Git e exige nova gravação do cartão para mudar
de versão.
