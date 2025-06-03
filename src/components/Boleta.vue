<script>
    import moment from 'moment';
    import 'moment/dist/locale/pt-br';

    moment.locale('pt-br');

    export default {
        data() {
            return {
                boleta: this.defaultBoleta(),
                produtos: [],
            }
        },
        mounted() {
            this.configuracaoInicial();
        },
        computed: {
            getFornecimentoCompleto() {
                if (this.boleta.fornecimentoPersonalizado) {
                    return `De ${moment(this.boleta.inicioFornecimento).format('DD/MM/YYYY')} a ${moment(this.boleta.fimFornecimento).format('DD/MM/YYYY')}`
                }
                else {
                    return `De ${this.boleta.inicioFornecimento} a ${this.boleta.fimFornecimento} - ${this.boleta.nomeProduto}`
                }

            },

            getPreco() {
                var sub = this.getSiglaSubmercado();
                if (this.boleta.tipo === 'fixo') {
                    return this.boleta.preco ? `<span class="unidade-negrito">  ${this.formatPrice(this.boleta.preco)}</span>` : `<span class="unidade-negrito"> - </span>`
                }
                else {
                    return this.boleta.preco ? `<span class="unidade-negrito">${this.boleta.tipo.toUpperCase()}  ${this.formatPrice(this.boleta.preco)}</span>` : `<span class="unidade-negrito">${this.boleta.tipo.toUpperCase()} -</span>`
                }
            },

            formatarDataBase() {
                if (this.boleta.dataBase === '') return 'N/A'
                return `${moment(this.boleta.dataBase).format('DD/MM/YYYY')}`
            }
        },
        methods: {

            defaultBoleta(){
                return {
                        direcao_raizen: "VENDEDOR",
                        direcao_contraparte: "COMPRADOR",
                        boletaCompra: false,
                        razaoSocialRaizen: 'RAIZEN POWER COMERCIALIZADORA DE ENERGIA LTDA - CNPJ 13.777.004/0001-22',
                        contraparte: '',
                        tipoEnergia: 'Energia Convencional',
                        submercado: 'Sudeste/Centro-Oeste',
                        fornecimentoPersonalizado: false,
                        inicioFornecimento: '',
                        fimFornecimento: '',
                        nomeProduto: '',
                        volume: '',
                        unidade: 'MWh',
                        flexibilidade: 'N/A',
                        sazonalidade: 'N/A',
                        modulacao: 'N/A',
                        preco: '',
                        tipo: 'fixo',
                        retusd: 'N/A',
                        reajuste: 'N/A',
                        dataBase: '',
                        condicaoPagamento: '6º dia útil do mês subsequente ao mês de fornecimento.',
                        garantia: 'REGISTRO CONTRA PAGAMENTO',
                        pisCofins: 'Estão inclusos no preço o PIS e a COFINS',
                        validadeProposta: ''
                };
            },

            configuracaoInicial() {

                this.boleta = this.defaultBoleta()

                this.produtos = []

                this.atualizarDataBoleta();
                this.atualizarListaProdutos();
                this.atualizarValidade();
            },

            getSiglaSubmercado() {
                var sub;
                switch (this.boleta.submercado) {
                    case "Sudeste/Centro-Oeste":
                        sub = "SE/CO";
                        break;
                    case "Sul":
                        sub = "S";
                        break;
                    case "Nordeste":
                        sub = "NE";
                        break;
                    case "Norte":
                        sub = "N";
                }
                return sub

            },
            atualizarDataBoleta() {
                this.dataBoleta = moment().format('DD/MM/YYYY')
            },
            atualizarValidade() {
                this.boleta.validadeProposta = `Até às 18:00 do dia ${moment().format('DD/MM/YYYY')}`
            },
            atualizarListaProdutos() {
                var hoje = moment();

                let dataRelativa = hoje.clone();
                const diaLimiteboletaMesAnterior = 15;
                if (hoje.date() < diaLimiteboletaMesAnterior){
                    dataRelativa = moment(hoje).subtract(1, 'months');
                }

                let produtosMensais = [];
                let produtosTrimestrais = [];
                let produtosSemestrais = [];
                let produtosAnuais = [];


                produtosMensais.push({
                    "nome": 'Personalizado',
                    "inicioFornecimento": '',
                    "fimFornecimento": ''
                })

                let numMesesLoop = 0;
                while (numMesesLoop <= 36) {

                    let mesRelativo = dataRelativa.month();

                    if (produtosMensais.length < 6) {
                        produtosMensais.push({
                            "nome": dataRelativa.format('MMM/YY').toUpperCase(),
                            "inicioFornecimento": dataRelativa.clone().startOf('month').format('DD/MM/YYYY'),
                            "fimFornecimento": dataRelativa.clone().endOf('month').format('DD/MM/YYYY')
                        })
                    }

                    if (mesRelativo % 3 === 0 && produtosTrimestrais.length < 4) {
                        let initForn = dataRelativa.clone().startOf('month');
                        let fimForn = dataRelativa.clone().add(2, 'months').endOf('month');
                        produtosTrimestrais.push({
                            "nome": `${initForn.format('Q[TRI] YY')}`,
                            "inicioFornecimento": initForn.format('DD/MM/YYYY'),
                            "fimFornecimento": fimForn.format('DD/MM/YYYY')
                        })
                    }

                    if (mesRelativo % 6 === 0 && produtosSemestrais.length < 4) {
                        let initForn = dataRelativa.clone().startOf('month');
                        let fimForn = dataRelativa.clone().add(5, 'months').endOf('month');
                        let semestre = Math.floor(dataRelativa.month() / 6) + 1
                        produtosSemestrais.push({
                            "nome": `${semestre}${initForn.format('[SEM] YY')}`,
                            "inicioFornecimento": initForn.format('DD/MM/YYYY'),
                            "fimFornecimento": fimForn.format('DD/MM/YYYY')
                        })
                    }

                    if (mesRelativo % 12 === 0 && produtosAnuais.length < 4) {
                        let initForn = dataRelativa.clone().startOf('month');
                        let fimForn = dataRelativa.clone().add(11, 'months').endOf('month');

                        produtosAnuais.push({
                            "nome": `${initForn.format('[ANO] YY')}`,
                            "inicioFornecimento": initForn.format('DD/MM/YYYY'),
                            "fimFornecimento": fimForn.format('DD/MM/YYYY')
                        })
                    }

                    numMesesLoop += 1;
                    dataRelativa = moment(dataRelativa).add(1, 'months')
                }
                this.produtos = this.produtos.concat(produtosMensais);
                this.produtos = this.produtos.concat(produtosTrimestrais);
                this.produtos = this.produtos.concat(produtosSemestrais);
                this.produtos = this.produtos.concat(produtosAnuais);

                this.boleta.inicioFornecimento = this.produtos[1].inicioFornecimento
                this.boleta.fimFornecimento = this.produtos[1].fimFornecimento
                this.boleta.nomeProduto = this.produtos[1].nome

            },

            validateInput() {
                let value = this.boleta.preco.replace(/[^0-9,]/g, "");
                
                const commaCount = (value.match(/,/g) || []).length;
                if (commaCount > 1) {
                    const firstCommaIndex = value.indexOf(',');
                    value = value.substring(0, firstCommaIndex + 1) + 
                           value.substring(firstCommaIndex + 1).replace(/,/g, '');
                }
                
                this.boleta.preco = value;
            },
            
            validateVolume() {
                // Store raw value without thousand separators for processing
                const rawValue = this.boleta.volume.replace(/\./g, '');
                
                // Only allow numbers and at most one comma
                let value = rawValue.replace(/[^0-9,]/g, "");
                
                const commaCount = (value.match(/,/g) || []).length;
                if (commaCount > 1) {
                    const firstCommaIndex = value.indexOf(',');
                    value = value.substring(0, firstCommaIndex + 1) + 
                           value.substring(firstCommaIndex + 1).replace(/,/g, '');
                }
                
                // Format the value with thousand separators and limit decimal places
                if (value.includes(',')) {
                    const [intPart, decPart] = value.split(',');
                    const limitedDecPart = decPart.substring(0, 6);
                    const formattedIntPart = intPart.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
                    value = `${formattedIntPart},${limitedDecPart}`;
                } else {
                    // If there's no comma, just format the integer part
                    value = value.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
                }
                
                this.boleta.volume = value;
            },

            mudancaReajuste() {
                if ( this.boleta.reajuste != 'N/A'){
                    this.boleta.dataBase = moment().startOf('month').format('YYYY-MM-DD')
                }
                else {
                    this.boleta.dataBase = ''
                }
            },

            mudancaProduto(e) {
                let prod = this.produtos.filter(
                    function (p) {
                        return p.nome == e.target.value
                    }
                );

                if (e.target.value === 'Personalizado')
                    this.boleta.fornecimentoPersonalizado = true
                else
                    this.boleta.fornecimentoPersonalizado = false

                this.boleta.inicioFornecimento = prod[0].inicioFornecimento
                this.boleta.fimFornecimento = prod[0].fimFornecimento
                this.boleta.nomeProduto = prod[0].nome

            },

            mudancaTipoEnergia() {
                if (this.boleta.tipoEnergia == "Energia Especial Incentivada 50%")
                    this.boleta.retusd = "R$ 35,00/MWh"
                else if (this.boleta.tipoEnergia == "Energia Especial Incentivada 100%")
                    this.boleta.retusd = "R$ 70,00/MWh"
                else if (this.boleta.tipoEnergia == "Energia Não-Especial incentivada 100%")
                    this.boleta.retusd = "R$ 70,00/MWh"
                else if (this.boleta.tipoEnergia == "Energia Não-Especial incentivada 50%")
                    this.boleta.retusd = "R$ 35,00/MWh"
                else
                    this.boleta.retusd = "N/A"
            },

            mudarDirecao(direcao) {

                if (direcao == "compra") {
                    this.boleta.boletaCompra = true;
                    this.boleta.direcao_raizen = 'COMPRADOR'
                    this.boleta.direcao_contraparte = 'VENDEDOR'
                } else {
                    this.boleta.boletaCompra = false;
                    this.boleta.direcao_raizen = 'VENDEDOR'
                    this.boleta.direcao_contraparte = 'COMPRADOR'
                }
            },

            copy_tabela() {
                var urlField = document.getElementById('boleta-preenchida');

                var range = document.createRange();
                var sel = window.getSelection();
                range.selectNodeContents(urlField);
                sel.removeAllRanges();
                sel.addRange(range);

                document.execCommand('copy');
                sel.removeAllRanges();
            },

            salvar_boleta() {
                const novaBoleta = { ...this.boleta };
                const contratos = JSON.parse(localStorage.getItem('contratos')) || [];
                contratos.push(novaBoleta);
                localStorage.setItem('contratos', JSON.stringify(contratos));
                this.configuracaoInicial();
                console.log(contratos)
            },

            limpar_storage() {
                localStorage.setItem('contratos', JSON.stringify([]));
            },

            formatPrice(price) {
                if (!price) return '';
                
                // If there's no comma, add ,00
                if (!price.includes(',')) {
                    return `${price},00`;
                }
                
                // Split by comma to get the integer and decimal parts
                const [intPart, decPart] = price.split(',');
                
                // Format integer part with thousand separators
                const formattedIntPart = intPart.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
                
                // Ensure decimal part has 2 digits
                const formattedDecPart = decPart ? 
                    (decPart.length === 1 ? `${decPart}0` : decPart.substring(0, 2)) : 
                    '00';
                
                return `${formattedIntPart},${formattedDecPart}`;
            },

        },
    }
</script>

<template>
    <div class="container">
        <div class="row">
            <div class="col-xl-7 col-xll-5">
                <table id="boleta-preenchida" class="boleta" rules="none">
                    <tr class="header">
                        <td>
                            <div class="logo">
                                <img src="./../assets/logo_raizen.png" width="126" height="54">
                            </div>
                        </td>
                        <td>
                            Proposta Comercial de Compra e Venda de Energia
                            <div class="data-pequena">Data: {{ dataBoleta }}</div>
                        </td>
                    </tr>
                    <tr>
                        <td colspan="2" class="separador">CONTRAPARTES:</td>
                    </tr>
                    <tr class="borda-inferior">
                        <td class="primeira-coluna">
                            {{ boleta.direcao_raizen }}:
                        </td>
                        <td style="font-size: 13px;">
                            {{ boleta.razaoSocialRaizen }}
                        </td>
                    </tr>
                    <tr>
                        <td class="primeira-coluna">{{ boleta.direcao_contraparte }}:</td>
                        <td>{{ boleta.contraparte }}</td>
                    </tr>

                    <tr>
                        <td colspan="2" class="separador">DADOS:</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">TIPO DE ENERGIA:</td>
                        <td>{{ boleta.tipoEnergia }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">RETUSD:</td>
                        <td>{{ boleta.retusd }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">SUBMERCADO:</td>
                        <td>{{ boleta.submercado }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">PERÍODO DE<br>FORNECIMENTO:</td>
                        <td> {{ getFornecimentoCompleto }} </td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">VOLUME:</td>
                        <td><span class="unidade-negrito"> {{ boleta.volume }} {{ boleta.unidade }}</span></td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">FLEXIBILIDADE:</td>
                        <td>{{ boleta.flexibilidade }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">SAZONALIDADE:</td>
                        <td>{{ boleta.sazonalidade }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">MODULAÇÃO:</td>
                        <td>{{ boleta.modulacao }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td rowspan="2" class="primeira-coluna">PREÇO:
                            <br>
                            (R$/MWh)
                        </td>
                        <td>
                            <span v-html="getPreco"></span>
                        </td>
                    </tr>
                    <tr class="borda-inferior">
                        <td class="info-italico">Em caso de atraso no pagamento, sobre o Preço, incidirá multa de 2%,
                            juros de mora de 1% e atualização monetária pelo IGP-M (FGV) cobrado pro rata die até o
                            efetivo pagamento.
                        </td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">REAJUSTE:</td>
                        <td>{{ boleta.reajuste }}</td>
                    </tr>

                    <tr>
                        <td class="primeira-coluna">DATA BASE:</td>
                        <td>{{ formatarDataBase }}</td>
                    </tr>

                    <tr>
                        <td colspan="2" class="separador">CONDIÇÕES GERAIS:</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td rowspan="2" class="primeira-coluna" style="text-align: start;">CONDIÇÃO DE PAGAMENTO:</td>
                        <td>
                            {{ boleta.condicaoPagamento }}
                        </td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="info-italico">Caso, por motivos imputados ao fornecedor, tais como: atraso no envio
                            de documentos, atraso no cadastro interno, envio incompleto de informações bancárias e
                            informações cadastrais, a data de pagamento será postergada por igual número de dias do
                            atraso sem qualquer prejuízo no registro e/ou validação da energia contratada.</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">GARANTIA:</td>
                        <td>{{ boleta.garantia }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td class="primeira-coluna">PIS/COFINS:</td>
                        <td>{{ boleta.pisCofins }}</td>
                    </tr>

                    <tr class="borda-inferior">
                        <td rowspan="2" class="primeira-coluna" style="text-align: start;">REGISTRO NA CCEE:</td>
                        <td>O registro/ajuste da energia contratada será realizado somente após o pagamento da
                            respectiva Nota Fiscal e conforme as Normas e Procedimentos de Comercialização.</td>
                    </tr>
                    <tr class="borda-inferior">
                        <td>Na hipótese do registro no CliqCCEE vir a ser ajustado ou cancelado pela CCEE em razão da
                            Resolução 957/2021 da ANEEL, o Vendedor deverá (i) efetuar o ressarcimento do valor
                            correspondente à quantidade de energia ajustada multiplicada pelo PLD do mês do ajuste,
                            acrescido da Retusd se aplicável, devido pelo Comprador à CCEE; (ii) recompor, no mês
                            subsequente ao ajuste pela CCEE, a quantidade da energia ajustada, mediante pagamento pelo
                            Comprador do PLD do mês de recomposição; e (iii) arcar com eventual penalidade por falta de
                            lastro de energia aplicada pela CCEE ao Comprador em razão do referido ajuste.</td>
                    </tr>
                    <tr class="borda-inferior">
                        <td class="primeira-coluna">PENALIDADE:</td>
                        <td>Após o aceite desta Proposta e até a assinatura do Contrato, caso uma das Partes descumpra
                            qualquer das obrigações previstas nesta Proposta, incorrerá em multa ao descumpridor no
                            valor correspondente a 100% (cem por cento) do valor total da contratação, considerando o
                            cálculo:
                            Multa = Volume de energia(MWh) previsto nesta Proposta x Preço previsto nesta Proposta.</td>
                    </tr>

                    <tr>
                        <td class="primeira-coluna">VALIDADE DA PROPOSTA:</td>
                        <td>{{ boleta.validadeProposta }}</td>
                    </tr>

                    <tr class="tabela-rodape">
                        <td colspan="2">
                            <div>Obs:</div>
                            <div>
                                <div class="observacao-amarela"> - Nossa razão social foi alterada para Raízen Power
                                    Comercializadora de Energia (anterior WX Energy Comercializadora de Energia Ltda).
                                    CNPJ
                                    e demais dados cadastrais foram mantidos</div>
                                <div v-show="boleta.boletaCompra"> - As notas fiscais deverão ser enviadas em até 3 DUs antes
                                    do
                                    vencimento</div>
                                <div> - Favor informar o cliqCCEE, mailing e dados bancários</div>
                            </div>
                        </td>
                    </tr>

                </table>

                <div class="row d-flex justify-content-center">
                    <div class="col-4">
                        <button class="btn btn-secondary mt-3" @click="copy_tabela">Copiar tabela</button>
                        <button class="btn btn-secondary mt-3" @click="salvar_boleta">Salvar boleta</button>
                        <button class="btn btn-secondary mt-3" @click="limpar_storage">Limpar storage</button>
                    </div>
                </div>
            </div>

            <div class="dados-entrada-boleta col-xl-5">
                <div class="row d-flex justify-content-around mt-3">
                    <button class="btn col-sm-5" @click="mudarDirecao('venda')"
                        :class="{ 'btn-danger': !boleta.boletaCompra, 'btn-light': boleta.boletaCompra,}">
                        Venda
                    </button>
                    <button class="btn col-sm-4" @click="mudarDirecao('compra')"
                        :class="{ 'btn-success': boleta.boletaCompra, 'btn-light': !boleta.boletaCompra}">
                        Compra
                    </button>
                </div>

                <div class="row mt-1 align-items-center">
                    <div class="col-3  mt-2">
                        CONTRAPARTE:
                    </div>
                    <div class="col-9  mt-2">
                        <input type="text" class="form-control" placeholder="Contraparte" v-model="boleta.contraparte">
                    </div>
                </div>

                <div class="row mt-3 align-items-center">

                    <div class="col-3">
                        FONTE:
                    </div>
                    <div class="col-9 d-flex justify-content-around">
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Energia Convencional"
                                v-model='boleta.tipoEnergia' @change="mudancaTipoEnergia">
                            <label class="form-check-label">CONV</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Energia Especial Incentivada 100%"
                                v-model='boleta.tipoEnergia' @change="mudancaTipoEnergia">
                            <label class="form-check-label">I1</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Energia Especial Incentivada 50%"
                                v-model='boleta.tipoEnergia' @change="mudancaTipoEnergia">
                            <label class="form-check-label">I5</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Energia Especial Incentivada 0%"
                                v-model='boleta.tipoEnergia' @change="mudancaTipoEnergia">
                            <label class="form-check-label">I0</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Energia Não-Especial incentivada 100%"
                                v-model='boleta.tipoEnergia' @change="mudancaTipoEnergia">
                            <label class="form-check-label">CQ1</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Energia Não-Especial incentivada 50%"
                                v-model='boleta.tipoEnergia' @change="mudancaTipoEnergia">
                            <label class="form-check-label">CQ5</label>
                        </div>
                    </div>

                </div>

                <div class="row mt-3 align-items-center">
                    <div class="col-3">
                        SUBMERCADO:
                    </div>
                    <div class="col-9 d-flex justify-content-around">
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Sudeste/Centro-Oeste"
                                v-model='boleta.submercado'>
                            <label class="form-check-label">Sudeste</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Sul" v-model='boleta.submercado'>
                            <label class="form-check-label">Sul</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Nordeste" v-model='boleta.submercado'>
                            <label class="form-check-label">Nordeste</label>
                        </div>

                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="Norte" v-model='boleta.submercado'>
                            <label class="form-check-label">Norte</label>
                        </div>
                    </div>
                </div>

                <div class="row mt-1 align-items-center">

                    <div class="col-8 mt-2">
                        <label class="visually-hidden">Preço</label>
                        <div class="input-group">
                            <div class="input-group-text">R$</div>
                            <input type="text" class="form-control" placeholder="Preço" v-model="(boleta.preco)"
                                @input="validateInput">
                        </div>
                    </div>

                    <div class="col-4 mt-2 radio-opcoes d-flex justify-content-center">
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="fixo" v-model='boleta.tipo'
                                @change="mudancaTipo">
                            <label class="form-check-label" for="inlineRadio1">Fixo</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="pld (+)" v-model='boleta.tipo'
                                @change="mudancaTipo">
                            <label class="form-check-label" for="inlineRadio2">PLD (+)</label>
                        </div>
                        <div class="form-check form-check-inline">
                            <input class="form-check-input" type="radio" value="pld (-)" v-model='boleta.tipo'
                                @change="mudancaTipo">
                            <label class="form-check-label" for="inlineRadio3">PLD (-)</label>
                        </div>
                    </div>
                </div>

                <div class="row mt-1 align-items-center">
                    <div class="col-8  mt-2">
                        <input type="text" class="form-control" placeholder="Volume" v-model="boleta.volume" @input="validateVolume">
                    </div>

                    <div class="col-4  mt-2 radio-opcoes">
                        <div class="row mt-1 justify-content-center">
                            <div class="col-4 mt-1">
                                <div class="form-check form-check-inline">
                                    <input class="form-check-input" type="radio" value="MWh" v-model='boleta.unidade'>
                                    <label class="form-check-label" for="inlineRadio1">MWh</label>
                                </div>
                            </div>
                            <div class="col-4 mt-1">
                                <div class="form-check form-check-inline">
                                    <input class="form-check-input" type="radio" value="MWm" v-model='boleta.unidade'>
                                    <label class="form-check-label" for="inlineRadio2">MWm</label>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="row mt-3 mb-3">
                    <div class="col-3">
                        <label for="exampleFormControlInput1" class="form-label">Fornecimento: </label>
                    </div>
                    <div class="col-9">
                        <select class="form-select" @change="mudancaProduto" v-model='boleta.nomeProduto'>
                            <option v-for="prod in produtos" :value="prod.nome" :key="prod.nome">{{ prod.nome }}
                            </option>
                        </select>
                    </div>
                    <div class="row mt-2 align-items-center justify-content-center" v-show="boleta.fornecimentoPersonalizado">
                        <div class="col-5">
                            <input type="date" class="form-control" v-model="boleta.inicioFornecimento">
                        </div>
                        a
                        <div class="col-5">
                            <input type="date" class="form-control" v-model="boleta.fimFornecimento">
                        </div>
                    </div>

                </div>

                <div class="row mt-1">
                    <div class="col-3">
                        FLEXIBILIDADE:
                    </div>
                    <div class="col-9">
                        <select class="form-select" v-model="boleta.flexibilidade">
                            <option value="N/A">N/A</option>
                            <option value="Flat">Flat</option>
                            <option value=" +/- 10%"> +/- 10%</option>
                            <option value=" +/- 20%"> +/- 20%</option>
                            <option value=" +/- 30%"> +/- 30%</option>
                        </select>
                    </div>
                </div>

                <div class="row mt-1">
                    <div class="col-3">
                        SAZONALIDADE:
                    </div>
                    <div class="col-9">
                        <select class="form-select" v-model="boleta.sazonalidade">
                            <option value="N/A">N/A</option>
                            <option value="Flat">Flat</option>
                            <option value=" +/- 10%"> +/- 10%</option>
                            <option value=" +/- 20%"> +/- 20%</option>
                            <option value=" +/- 30%"> +/- 30%</option>
                        </select>
                    </div>
                </div>


                <div class="row mt-1">
                    <div class="col-3">
                        MODULAÇÃO :
                    </div>
                    <div class="col-9">
                        <select class="form-select" v-model="boleta.modulacao">
                            <option value="N/A">N/A</option>
                            <option value="Flat">Flat</option>
                            <option value=" +/- 10%"> +/- 10%</option>
                            <option value=" +/- 20%"> +/- 20%</option>
                            <option value=" +/- 30%"> +/- 30%</option>
                        </select>
                    </div>
                </div>


                <div class="row mt-1">
                    <div class="col-3">
                        REAJUSTE :
                    </div>
                    <div class="col-9">
                        <select class="form-select" v-model="boleta.reajuste" @change="mudancaReajuste">
                            <option value="N/A">N/A</option>
                            <option
                                value="Pela variação positiva do IPCA, a partir da data base ao início do fornecimento">
                                IPCA</option>
                        </select>
                    </div>
                </div>


                <div class="row mt-1">
                    <div class="col-3">
                        DATA BASE :
                    </div>
                    <div class="col-9">
                        <input type="date" class="form-control" v-model="boleta.dataBase">
                    </div>
                </div>

                <div class="row mt-1 align-items-center justify-content-center">
                    <div class="col-3">
                        COND. PAGAMENTO :
                    </div>
                    <div class="col-9">
                        <input type="text" class="form-control" v-model="boleta.condicaoPagamento">
                    </div>
                </div>


                <div class="row mt-1">
                    <div class="col-3">
                        GARANTIA :
                    </div>
                    <div class="col-9">
                        <select class="form-select" v-model="boleta.garantia">
                            <option value="REGISTRO CONTRA PAGAMENTO">REGISTRO CONTRA PAGAMENTO</option>
                            <option value="AVAL CORPORATIVO">AVAL CORPORATIVO</option>
                            <option value="CARTA DE FIANÇA BANCÁRIA">CARTA DE FIANÇA BANCÁRIA </option>
                            <option value="CARTA FIANÇA CORPORATIVA">CARTA FIANÇA CORPORATIVA</option>
                            <option value="SEGURO GARANTIA">SEGURO GARANTIA</option>
                            <option value="CAUÇÃO">CAUÇÃO</option>
                            <option value="GARANTIA CDB">GARANTIA CDB</option>
                            <option value="FIANÇA BANCÁRIA DE BANCO DE PRIMEIRA LINHA">FIANÇA BANCÁRIA DE BANCO DE
                                PRIMEIRA
                                LINHA</option>
                        </select>
                    </div>
                </div>


                <div class="row mt-1">
                    <div class="col-3">
                        VALIDADE :
                    </div>
                    <div class="col-9">
                        <input type="text" class="form-control" placeholder="Validade" v-model="boleta.validadeProposta">
                    </div>
                </div>

                <div class="row d-flex justify-content-center">
                    <div class="col-4">
                        <button class="btn btn-secondary mt-3" @click="configuracaoInicial">Resetar os dados</button>
                    </div>
                </div>
            </div>

        </div>
    </div>
</template>

<style>
    .boleta {
        width: 650px;
        /* max-width: 650px; */
        font-family: 'Calibri';
        font-size: 10pt;
    }

    .logo {
        display: flex;
        justify-content: center;
        align-items: center;
    }

    table {
        border-collapse: collapse;

    }

    tr td {
        border-bottom: none #000000;
        border-top: none #000000;
        border-left: none #000000;
        border-right: none #000000;
    }

    .borda-inferior {
        text-align: justify;
    }

    .borda-inferior td {
        border-bottom: 1px dotted #000000 !important;
        border-top: none #000000;
        border-left: none #000000;
        border-right: none #000000;
        text-align: justify;
    }

    .header {
        background-color: #790571;
        color: #FFFFFF;
        font-size: 16.5pt;
        font-weight: bold;
    }

    .primeira-coluna {
        color: #790571;
        font-weight: bold;
    }

    .tabela-rodape {
        background-color: #790571;
        color: #FFFFFF;
        font-weight: bold;
    }

    .observacao-amarela {
        color: #FFD965;
    }

    .separador {
        background-color: #4EA72E;
        font-weight: bold;
        color: #FFFFFF;
    }

    .data-pequena {
        font-size: 10pt;
        color: #FFFFFF;
        font-weight: bold;
    }

    .unidade-negrito {
        font-weight: bold;
    }

    .info-italico {
        font-style: italic;
    }

    .radio-opcoes {
        font-size: 9pt;
    }
</style>