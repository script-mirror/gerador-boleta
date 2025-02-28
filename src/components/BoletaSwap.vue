<script>
import moment from 'moment';
import 'moment/dist/locale/pt-br';

moment.locale('pt-br');

export default {
    data() {
        return {
            // boleta: this.defaultBoleta(),
            boleta: {
                // razaoSocialRaizen: '',
                contraparteCompra: 'Raizen',
                contraparteVenda: 'Big'
            },
            // produtos: [],
            dataBoleta: null,
        }
    },
    mounted() {
        this.dataBoleta = moment().format('DD/MM/YYYY')
    },
}

</script>

<template>
    <!-- <h2>Hello</h2> -->
    <div class="container">
        <div class="row">
            <table id="boleta-preenchida" class="boleta" rules="none">
                <tr class="header">
                    <td>
                        <div class="logo">
                            <img src="./../assets/logo_raizen.png" width="126" height="54">
                        </div>
                    </td>
                    <td colspan="2">
                        Proposta Comercial de Compra e Venda de Energia
                        <div class="data-pequena">Data: {{ dataBoleta }}</div>
                    </td>
                </tr>

                <tr>
                    <td colspan="3" class="separador">CONTRAPARTES:</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">Vendedor</td>
                    <td class="borda-direita">{{ boleta.contraparteVenda }}</td>
                    <td>{{ boleta.contraparteCompra }}</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">Comprador</td>
                    <td class="borda-direita">{{ boleta.contraparteCompra }}</td>
                    <td>{{ boleta.contraparteVenda }}</td>
                </tr>
                <tr>
                    <td colspan="3" class="separador">Dados:</td>
                </tr>
                <tr class="borda-inferior">
                    <td class="primeira-coluna">TIPO DE ENERGIA:</td>
                    <td class="borda-direita">{{ boleta.tipoEnergia }}</td>
                    <td>{{ boleta.tipoEnergia }}</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">RETUSD:</td>
                    <td class="borda-direita">{{ boleta.retusd }}</td>
                    <td>{{ boleta.retusd }}</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">SUBMERCADO:</td>
                    <td class="borda-direita">{{ boleta.submercado }}</td>
                    <td>{{ boleta.submercado }}</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">PERÍODO DE<br>FORNECIMENTO:</td>
                    <td class="borda-direita"> {{ getFornecimentoCompleto }} </td>
                    <td> {{ getFornecimentoCompleto }} </td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">VOLUME:</td>
                    <td class="borda-direita"><span class="unidade-negrito"> {{ boleta.volume }} {{ boleta.unidade }}</span></td>
                    <td><span class="unidade-negrito"> {{ boleta.volume }} {{ boleta.unidade }}</span></td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">FLEXIBILIDADE:</td>
                    <td class="borda-direita">{{ boleta.flexibilidade }}</td>
                    <td>{{ boleta.flexibilidade }}</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">SAZONALIDADE:</td>
                    <td class="borda-direita">{{ boleta.sazonalidade }}</td>
                    <td>{{ boleta.sazonalidade }}</td>
                </tr>

                <tr class="borda-inferior">
                    <td class="primeira-coluna">MODULAÇÃO:</td>
                    <td class="borda-direita">{{ boleta.modulacao }}</td>
                    <td>{{ boleta.modulacao }}</td>
                </tr>

                <tr class="borda-inferior">
                        <td rowspan="2" class="primeira-coluna">PREÇO:</td>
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
                        <td rowspan="2" class="primeira-coluna">CONDIÇÃO DE PAGAMENTO:</td>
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
                        <td rowspan="2" class="primeira-coluna">REGISTRO NA CCEE:</td>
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
        </div>
    </div>
</template>


<style>
    .borda-inferior td {
        border-bottom: 1px dotted #000000 !important;
        border-top: none #000000;
        border-left: none #000000;
        border-right: none #000000;
    }
    td.borda-direita {
        border-bottom: none #000000;
        border-top: none #000000;
        border-left: none #000000;
        border-right: 1px dotted #000000 !important;
    }
</style>