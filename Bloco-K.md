### Registro K001 (Abertura do Bloco K)

***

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

### Registro K010 (Tipo de Leiaute)

***

**EFD Fiscal** ( obrigatoriedade a partir de 2023 ( v17 do layout ) )

* Simplificado

```cs

var reg = new EFDFiscal.BlocoK.RegistroK010
{
    IndTpLeiaute = IndTpLeiaute.Simplificado
};

```

* Completo

```cs

var reg = new EFDFiscal.BlocoK.RegistroK010
{
    IndTpLeiaute = IndTpLeiaute.Completo
};

```

* Restrito aos Saldos de Estoque

```cs

var reg = new EFDFiscal.BlocoK.RegistroK010
{
    IndTpLeiaute = IndTpLeiaute.RestritoSaldoEstoque
};

```

**Nota do Contador**
> \o

**Nota do Desenvolvedor**
> o/