**Registro [K001] (Abertura do Bloco K)**

**EFD Fiscal** ( obrigatoriedade a partir de 2016 ( v10 do layout ) )

* Com Dados

```cs

var reg = new EFDFiscal.BlocoK.RegistroK001
{
    IndMov = IndMovimento.BlocoComDados
};

```

* Sem Dados

```cs

var reg = new EFDFiscal.BlocoK.RegistroK001
{
    IndMov = IndMovimento.BlocoSemDados
};

```

**Nota do Contador**
> \o

**Nota do Desenvolvedor**
> o/
