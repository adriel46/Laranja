    <div className="flex items-center gap-3">
      <button
        onClick={() => setView('loja')}
        className={`px-3 py-2 rounded-xl font-medium ${view === 'loja' ? 'bg-white text-[#FF6F3C]' : 'bg-white/20 text-white'}`}
      >
        Loja
      </button>
      <button
        onClick={() => setView('admin')}
        className={`px-3 py-2 rounded-xl font-medium ${view === 'admin' ? 'bg-white text-[#FF6F3C]' : 'bg-white/20 text-white'}`}
      >
        Painel
      </button>
    </div>
  </header>

  <main className="p-6">
    {view === 'loja' && (
      <div>
        <section className="text-center mb-6">
          <h2 className="text-2xl font-bold text-gray-800">Bem-vindo ao catálogo da Lente Urbana 👓</h2>
          <p className="text-gray-600 mt-2">Óculos estilosos, armações e acessórios — entrega rápida.</p>
        </section>

        <div className="flex flex-col sm:flex-row gap-4 items-center justify-between mb-6">
          <div className="flex gap-2 w-full sm:w-auto">
            <input value={search} onChange={e => setSearch(e.target.value)} placeholder="Buscar produto" className="border p-2 rounded-xl w-full sm:w-64" />
            <select value={categoriaFilter} onChange={e => setCategoriaFilter(e.target.value)} className="border p-2 rounded-xl">
              <option value="">Todas</option>
              <option value="sol">Óculos de Sol</option>
              <option value="grau">Óculos de Grau</option>
              <option value="armação">Armações</option>
              <option value="acessorio">Acessórios</option>
            </select>
          </div>
          <a href={`https://wa.me/${whatsappNumber}?text=Olá! Gostaria de mais informações sobre os produtos da Lente Urbana.`} target="_blank" rel="noreferrer" className="hidden sm:inline-flex items-center gap-2 bg-green-500 text-white px-4 py-2 rounded-xl shadow">
            <svg xmlns="http://www.w3.org/2000/svg" className="w-5 h-5" viewBox="0 0 24 24" fill="white"><path d="M12 .5C5.65.5.5 5.65.5 12c0 2.1.55 4.15 1.6 5.95L.5 23.5l5.7-1.55C8 23 10 23.5 12 23.5c6.35 0 11.5-5.15 11.5-11.5S18.35.5 12 .5zm0 21c-1.85 0-3.65-.5-5.2-1.45l-.35-.2-3.35.9.9-3.25-.25-.35C3.55 15.7 3 13.9 3 12 3 6.5 7.5 2 13 2s10 4.5 10 10-4.5 10-10 10zm5.05-7.45c-.25-.1-1.5-.75-1.75-.85s-.4-.1-.55.15c-.15.25-.65.85-.8 1-.15.15-.3.2-.55.1s-1.05-.4-2-1.25c-.75-.65-1.25-1.45-1.4-1.7s-.02-.4.13-.55c.13-.13.25-.3.38-.45.12-.15.17-.25.25-.4.08-.15.05-.3 0-.4-.05-.1-.55-1.3-.75-1.75-.2-.45-.4-.4-.55-.4h-.45c-.15 0-.4.05-.6.25-.2.25-.8.8-.8 1.95s.85 2.25.95 2.4c.1.15 1.65 2.55 4 3.6.55.25.98.4 1.3.5.55.15 1.05.13 1.45.08.45-.07 1.5-.6 1.7-1.18.2-.58.2-1.08.15-1.18-.05-.1-.25-.2-.5-.3z"/></svg>
            Contato
          </a>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
          {produtos.filter(p => (
            (!categoriaFilter || p.categoria === categoriaFilter) &&
            (!search || p.nome.toLowerCase().includes(search.toLowerCase()))
          )).map(prod => (
            <div key={prod.id} className="bg-white rounded-2xl shadow-md p-4 flex flex-col items-center">
              <img src={prod.imagem || 'https://via.placeholder.com/300'} alt={prod.nome} className="rounded-xl mb-4 w-40 h-40 object-cover" />
              <h3 className="text-lg font-semibold text-gray-800">{prod.nome}</h3>
              <p className="text-[#FF6F3C] font-bold mt-2">{prod.preco}</p>
              <p className="text-sm text-gray-500 mt-1">{prod.categoria}</p>
              <div className="mt-4 flex gap-2">
                <a href={`https://wa.me/${whatsappNumber}?text=${encodeURIComponent(`Olá! Tenho interesse no produto: ${prod.nome} - ${prod.preco}`)}`} target="_blank" rel="noreferrer" className="px-3 py-2 rounded-xl bg-[#FF6F3C] text-white font-medium">Comprar</a>
                <a href={`mailto:contato@lenteurbana.com?subject=${encodeURIComponent(`Pedido - ${prod.nome}`)}&body=${encodeURIComponent(`Gostaria de mais informações sobre ${prod.nome} (${prod.preco})`)}`} className="px-3 py-2 rounded-xl border">Email</a>
              </div>
            </div>
          ))}
        </div>

        {produtos.length === 0 && (
          <div className="text-center text-gray-500 mt-8">Nenhum produto cadastrado. Entre no Painel para adicionar.</div>
        )}

        {/* Botão WhatsApp flutuante mobile */}
        <a href={`https://wa.me/${whatsappNumber}?text=${encodeURIComponent('Olá! Gostaria de mais informações sobre os produtos da Lente Urbana.')}`} target="_blank" rel="noreferrer" className="fixed bottom-6 right-6 bg-green-500 p-4 rounded-full shadow-lg sm:hidden">
          <svg xmlns="http://www.w3.org/2000/svg" className="w-6 h-6" viewBox="0 0 24 24" fill="white"><path d="M12 .5C5.65.5.5 5.65.5 12c0 2.1.55 4.15 1.6 5.95L.5 23.5l5.7-1.55C8 23 10 23.5 12 23.5c6.35 0 11.5-5.15 11.5-11.5S18.35.5 12 .5zm0 21c-1.85 0-3.65-.5-5.2-1.45l-.35-.2-3.35.9.9-3.25-.25-.35C3.55 15.7 3 13.9 3 12 3 6.5 7.5 2 13 2s10 4.5 10 10-4.5 10-10 10zm5.05-7.45c-.25-.1-1.5-.75-1.75-.85s-.4-.1-.55.15c-.15.25-.65.85-.8 1-.15.15-.3.2-.55.1s-1.05-.4-2-1.25c-.75-.65-1.25-1.45-1.4-1.7s-.02-.4.13-.55c.13-.13.25-.3.38-.45.12-.15.17-.25.25-.4.08-.15.05-.3 0-.4-.05-.1-.55-1.3-.75-1.75-.2-.45-.4-.4-.55-.4h-.45c-.15 0-.4.05-.6.25-.2.25-.8.8-.8 1.95s.85 2.25.95 2.4c.1.15 1.65 2.55 4 3.6.55.25.98.4 1.3.5.55.15 1.05.13 1.45.08.45-.07 1.5-.6 1.7-1.18.2-.58.2-1.08.15-1.18-.05-.1-.25-.2-.5-.3z"/></svg>
        </a>
      </div>
    )}

    {view === 'admin' && (
      <div className="max-w-4xl mx-auto">
        {!adminAuth ? (
          <div className="bg-white p-6 rounded-2xl shadow text-center">
            <h3 className="text-lg font-bold mb-2">Painel Administrativo - Lente Urbana</h3>
            <p className="text-sm text-gray-500 mb-4">Digite a senha para acessar (senha padrão: <strong>lente2025</strong>)</p>
            <input type="password" value={adminPass} onChange={e => setAdminPass(e.target.value)} className="border p-2 rounded-xl w-full mb-4" placeholder="Senha" />
            <div className="flex gap-2 justify-center">
              <button onClick={handleAdminLogin} className="px-4 py-2 bg-[#FF6F3C] text-white rounded-xl">Entrar</button>
              <button onClick={() => { setView('loja'); setAdminPass(''); }} className="px-4 py-2 border rounded-xl">Voltar à loja</button>
            </div>
          </div>
        ) : (
          <AdminPanel produtos={produtos} addProduto={addProduto} updateProduto={updateProduto} removeProduto={removeProduto} logout={() => { setAdminAuth(false); setView('loja'); }} />
        )}
      </div>
    )}
  </main>

  <footer className="bg-gray-100 text-center py-6 text-gray-600 mt-6">
    <p>© {new Date().getFullYear()} Lente Urbana - Todos os direitos reservados</p>
  </footer>
</div>
