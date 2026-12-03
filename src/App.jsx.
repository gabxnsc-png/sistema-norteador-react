import { useState, useEffect } from 'react';
import './App.css';

function App() {
  const [veiculo, setVeiculo] = useState({
    marca: '',
    modelo: '',
    placa: '',
    ano: ''
  });

  const [valido, setValido] = useState(false);
  const [requisicao, setRequisicao] = useState('');

  const erros = {
    marca: veiculo.marca.trim().length < 2,
    modelo: veiculo.modelo.trim().length < 2,
    placa: !/^[A-Z]{3}[0-9][A-Z0-9][0-9]{2}$/.test(veiculo.placa),
    ano: !/^\d{4}$/.test(veiculo.ano) ||
      Number(veiculo.ano) < 1900 ||
      Number(veiculo.ano) > new Date().getFullYear() + 1
  };

  useEffect(() => {
    setValido(
      veiculo.marca.trim().length >= 2 &&
      veiculo.modelo.trim().length >= 2 &&
      /^[A-Z]{3}[0-9][A-Z0-9][0-9]{2}$/.test(veiculo.placa) &&
      /^\d{4}$/.test(veiculo.ano) &&
      Number(veiculo.ano) >= 1900 &&
      Number(veiculo.ano) <= new Date().getFullYear() + 1
    );
  }, [veiculo]);

  function alterarCampo(event) {
    const { name, value } = event.target;

    setVeiculo(anterior => ({
      ...anterior,
      [name]: name === 'placa' ? value.toUpperCase() : value
    }));

    setRequisicao('');
  }

  function salvar(event) {
    event.preventDefault();

    if (!valido) return;

    const dados = {
      ...veiculo,
      ano: Number(veiculo.ano)
    };

    const post = {
      method: 'POST',
      url: '/api/veiculos',
      headers: {
        'Content-Type': 'application/json'
      },
      body: dados
    };

    setRequisicao(JSON.stringify(post, null, 2));
  }

  return (
    <main className="container">
      <h1>Sistema Norteador</h1>
      <h2>Cadastro de veículos</h2>

      <form onSubmit={salvar}>
        <label>Marca</label>
        <input
          name="marca"
          value={veiculo.marca}
          onChange={alterarCampo}
          placeholder="Ex.: Fiat"
        />
        {erros.marca && <small>Informe uma marca válida.</small>}

        <label>Modelo</label>
        <input
          name="modelo"
          value={veiculo.modelo}
          onChange={alterarCampo}
          placeholder="Ex.: Uno"
        />
        {erros.modelo && <small>Informe um modelo válido.</small>}

        <label>Placa</label>
        <input
          name="placa"
          value={veiculo.placa}
          onChange={alterarCampo}
          placeholder="Ex.: ABC1D23"
          maxLength={7}
        />
        {erros.placa && <small>Informe uma placa válida.</small>}

        <label>Ano</label>
        <input
          type="number"
          name="ano"
          value={veiculo.ano}
          onChange={alterarCampo}
          placeholder="Ex.: 2020"
        />
        {erros.ano && <small>Informe um ano válido.</small>}

        <button type="submit" disabled={!valido}>
          Salvar
        </button>
      </form>

      {requisicao && (
        <section>
          <h3>Requisição POST gerada</h3>
          <pre>{requisicao}</pre>
        </section>
      )}
    </main>
  );
}

export default App;
