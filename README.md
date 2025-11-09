<?php
// index.php - Gerador de Currículos simples em PHP
// Coloque este arquivo em um servidor com PHP (ex: XAMPP, MAMP, LAMP)
// A página contém: formulário com campos dinâmicos (JS/jQuery), processamento em PHP
// Ao enviar, o usuário verá o currículo formatado e poderá imprimir/salvar como PDF via navegador.

function esc($v){
    return htmlspecialchars(trim($v), ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

$isPost = $_SERVER['REQUEST_METHOD'] === 'POST';
?>
<!doctype html>
<html lang="pt-BR">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Gerador de Currículos</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/normalize.css@8.0.1/normalize.css">
    <style>
        /* Estilos simples e modernos */
        :root{ --accent:#2b6cb0; --muted:#6b7280; --card:#fff; --bg:#f4f6f8 }
        body{ font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; background:var(--bg); color:#222; padding:24px }
        .container{ max-width:1000px; margin:0 auto }
        .grid{ display:grid; grid-template-columns: 1fr 380px; gap:20px }
        .card{ background:var(--card); border-radius:12px; padding:18px; box-shadow:0 6px 18px rgba(16,24,40,.06) }
        h1{ margin:0 0 12px; font-size:20px }
        label{ display:block; font-size:13px; color:var(--muted); margin:8px 0 4px }
        input[type="text"], input[type="email"], input[type="tel"], textarea, select{ width:100%; padding:10px; border-radius:8px; border:1px solid #e6e9ef; box-sizing:border-box }
        textarea{ min-height:90px }
        .row{ display:flex; gap:10px }
        .row > *{ flex:1 }
        .btn{ display:inline-block; background:var(--accent); color:#fff; padding:8px 12px; border-radius:8px; text-decoration:none; border:none; cursor:pointer }
        .btn.ghost{ background:transparent; color:var(--accent); border:1px solid #cfe0f6 }
        .muted{ color:var(--muted); font-size:13px }
        .small{ font-size:13px }
        .actions{ display:flex; gap:8px; align-items:center }
        .list{ margin:8px 0 }
        .field-group{ margin-bottom:12px }
        .dynamic-item{ border:1px dashed #e6e9ef; padding:10px; border-radius:8px; margin-bottom:8px; position:relative }
        .dynamic-item .remove{ position:absolute; right:8px; top:8px; background:#fff; border:1px solid #f1f3f5; padding:4px 6px; border-radius:6px; cursor:pointer }
        /* Preview de currículo */
        .resume{ padding:18px }
        .resume header{ display:flex; gap:16px; align-items:center }
        .avatar{ width:90px; height:90px; border-radius:8px; background:linear-gradient(135deg,#e2e8f0,#cfe0f6); display:flex; align-items:center; justify-content:center; font-weight:700; color:#1a202c }
        .name{ font-size:20px; font-weight:700 }
        .subtitle{ color:var(--muted); font-size:13px }
        .section{ margin-top:12px }
        .section h3{ margin:0 0 8px; font-size:14px }
        .skill-tag{ display:inline-block; padding:6px 10px; border-radius:999px; background:#f1f5f9; margin:4px 4px 0 0; font-size:13px }
        @media (max-width:920px){ .grid{ grid-template-columns: 1fr; } .container{ padding:8px } }
    </style>
</head>
<body>
<div class="container">
    <div class="grid">
        <div>
            <div class="card">
                <h1>Gerador de Currículos</h1>
                <p class="muted">Preencha seus dados no formulário. Use os botões "Adicionar" para inserir experiências, formações e certificados dinamicamente.</p>
                <form method="post" id="cvForm">
                    <div class="field-group">
                        <label>Nome completo</label>
                        <input type="text" name="nome" required placeholder="Ex: Maria da Silva">
                    </div>
                    <div class="row">
                        <div class="field-group">
                            <label>E-mail</label>
                            <input type="email" name="email" placeholder="seu@exemplo.com">
                        </div>
                        <div class="field-group">
                            <label>Telefone</label>
                            <input type="tel" name="telefone" placeholder="(41) 9 9999-9999">
                        </div>
                    </div>
                    <div class="field-group">
                        <label>Endereço</label>
                        <input type="text" name="endereco" placeholder="Cidade - Estado">
                    </div>
                    <div class="field-group">
                        <label>Resumo profissional (opcional)</label>
                        <textarea name="resumo" placeholder="Breve descrição sobre você, objetivo profissional..."></textarea>
                    </div>

                    <!-- Experiências Dinâmicas -->
                    <div class="field-group">
                        <label>Experiências profissionais</label>
                        <div id="experiencias" class="list">
                            <!-- itens adicionados por JS -->
                        </div>
                        <div class="actions">
                            <button type="button" id="addExp" class="btn ghost">+ Adicionar experiência</button>
                            <span class="muted small">Inclua cargo, empresa, período e descrição.</span>
                        </div>
                    </div>

                    <!-- Formação Dinâmica -->
                    <div class="field-group">
                        <label>Formação acadêmica</label>
                        <div id="formacoes" class="list"></div>
                        <div class="actions">
                            <button type="button" id="addForm" class="btn ghost">+ Adicionar formação</button>
                            <span class="muted small">Curso, instituição e período.</span>
                        </div>
                    </div>

                    <!-- Certificados / Cursos -->
                    <div class="field-group">
                        <label>Certificados / Cursos</label>
                        <div id="certificados" class="list"></div>
                        <div class="actions">
                            <button type="button" id="addCert" class="btn ghost">+ Adicionar certificado</button>
                        </div>
                    </div>

                    <!-- Habilidades (simples) -->
                    <div class="field-group">
                        <label>Habilidades (separadas por vírgula)</label>
                        <input type="text" name="habilidades" placeholder="Ex: Excel, Suporte ao cliente, Ventilação mecânica">
                    </div>

                    <div style="display:flex; gap:8px; margin-top:12px; align-items:center">
                        <button type="submit" class="btn">Gerar currículo</button>
                        <button type="button" id="limpar" class="btn ghost">Limpar formulário</button>
                        <div class="muted small">Ao gerar, visualize e use "Imprimir" do navegador para salvar em PDF.</div>
                    </div>
                </form>
            </div>
        </div>

        <aside>
            <div class="card">
                <h3>Pré-visualização rápida</h3>
                <div id="livePreview" class="resume muted small">
                    Preencha o formulário para ver a pré-visualização aqui. A pré-visualização atualiza enquanto você digita.
                </div>
                <hr style="margin:12px 0">
                <div class="muted small">Dicas:</div>
                <ul class="muted small">
                    <li>Use frases curtas e objetivas no resumo.</li>
                    <li>Ordene experiências da mais recente para a mais antiga.</li>
                    <li>Para salvar em PDF, utilize a função "Imprimir" do navegador e escolha "Salvar como PDF".</li>
                </ul>
            </div>

            <div style="margin-top:12px" class="card">
                <h3>Exportação</h3>
                <p class="muted small">Após gerar, você pode imprimir/baixar. Se quiser exportar como HTML estático, copie o conteúdo da visualização e cole em um arquivo .html.</p>
            </div>
        </aside>
    </div>

    <?php if($isPost):
        // Processa os dados e monta o currículo
        $nome = isset($_POST['nome']) ? esc($_POST['nome']) : '';
        $email = isset($_POST['email']) ? esc($_POST['email']) : '';
        $telefone = isset($_POST['telefone']) ? esc($_POST['telefone']) : '';
        $endereco = isset($_POST['endereco']) ? esc($_POST['endereco']) : '';
        $resumo = isset($_POST['resumo']) ? nl2br(esc($_POST['resumo'])) : '';

        // Arrays dinâmicos
        $exp_titulos = isset($_POST['exp_titulo']) ? $_POST['exp_titulo'] : [];
        $exp_empresas = isset($_POST['exp_empresa']) ? $_POST['exp_empresa'] : [];
        $exp_periodos = isset($_POST['exp_periodo']) ? $_POST['exp_periodo'] : [];
        $exp_descr = isset($_POST['exp_descricao']) ? $_POST['exp_descricao'] : [];

        $for_cursos = isset($_POST['for_curso']) ? $_POST['for_curso'] : [];
        $for_inst = isset($_POST['for_instituicao']) ? $_POST['for_instituicao'] : [];
        $for_periodos = isset($_POST['for_periodo']) ? $_POST['for_periodo'] : [];

        $certs = isset($_POST['cert_nome']) ? $_POST['cert_nome'] : [];

        $habilidades = isset($_POST['habilidades']) ? array_map('trim', explode(',', $_POST['habilidades'])) : [];
    ?>

    <div style="margin-top:18px">
        <div class="card">
            <h2>Currículo gerado</h2>
            <div class="resume" id="generatedResume">
                <header>
                    <div class="avatar"><?php echo strtoupper(substr($nome,0,1)); ?></div>
                    <div>
                        <div class="name"><?php echo $nome ?: '—'; ?></div>
                        <div class="subtitle"><?php echo $resumo ?: 'Resumo profissional não fornecido.'; ?></div>
                        <div class="muted"><?php echo esc($email) . ($telefone ? ' • ' . esc($telefone) : '') . ($endereco ? ' • ' . esc($endereco) : ''); ?></div>
                    </div>
                </header>

                <?php if(!empty($exp_titulos) && is_array($exp_titulos)): ?>
                    <div class="section">
                        <h3>Experiência profissional</h3>
                        <?php
                        for($i=0;$i<count($exp_titulos);$i++):
                            $t = esc($exp_titulos[$i]);
                            $c = isset($exp_empresas[$i]) ? esc($exp_empresas[$i]) : '';
                            $p = isset($exp_periodos[$i]) ? esc($exp_periodos[$i]) : '';
                            $d = isset($exp_descr[$i]) ? nl2br(esc($exp_descr[$i])) : '';
                            if($t || $c || $d):
                        ?>
                            <div style="margin-bottom:10px">
                                <strong><?php echo $t ?: $c; ?></strong>
                                <div class="muted small"><?php echo $c; ?><?php echo $p ? ' • ' . $p : ''; ?></div>
                                <?php if($d): ?><p style="margin:6px 0 0"><?php echo $d; ?></p><?php endif; ?>
                            </div>
                        <?php
                            endif;
                        endfor;
                        ?>
                    </div>
                <?php endif; ?>

                <?php if(!empty($for_cursos) && is_array($for_cursos)): ?>
                    <div class="section">
                        <h3>Formação</h3>
                        <?php
                        for($i=0;$i<count($for_cursos);$i++):
                            $curso = esc($for_cursos[$i]);
                            $inst = isset($for_inst[$i]) ? esc($for_inst[$i]) : '';
                            $per = isset($for_periodos[$i]) ? esc($for_periodos[$i]) : '';
                            if($curso || $inst):
                        ?>
                            <div style="margin-bottom:8px">
                                <strong><?php echo $curso; ?></strong>
                                <div class="muted small"><?php echo $inst; ?><?php echo $per ? ' • ' . $per : ''; ?></div>
                            </div>
                        <?php
                            endif;
                        endfor;
                        ?>
                    </div>
                <?php endif; ?>

                <?php if(!empty($certs) && is_array($certs)): ?>
                    <div class="section">
                        <h3>Certificados / Cursos</h3>
                        <ul>
                            <?php foreach($certs as $c): if(trim($c) === '') continue; ?>
                                <li><?php echo esc($c); ?></li>
                            <?php endforeach; ?>
                        </ul>
                    </div>
                <?php endif; ?>

                <?php if(!empty($habilidades)): ?>
                    <div class="section">
                        <h3>Habilidades</h3>
                        <?php foreach($habilidades as $h): if($h==='') continue; ?><span class="skill-tag"><?php echo esc($h); ?></span><?php endforeach; ?>
                    </div>
                <?php endif; ?>

                <div style="margin-top:12px; display:flex; gap:8px; align-items:center">
                    <button class="btn" onclick="window.print()">Imprimir / Salvar como PDF</button>
                    <button class="btn ghost" id="downloadHtml">Baixar como HTML</button>
                    <a href="#" class="btn ghost" onclick="location.href=location.href; return false;">Gerar outro</a>
                </div>
            </div>
        </div>
    </div>
    <?php endif; ?>
</div>

<!-- Scripts -->
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script>
(function($){
    // Funções para adicionar blocos dinâmicos
    function makeExperienceItem(){
        return $('\
            <div class="dynamic-item exp-item">\
                <button type="button" class="remove">Remover</button>\
                <label>Título / Cargo</label>\
                <input type="text" name="exp_titulo[]" placeholder="Ex: Técnico de Enfermagem">\
                <div class="row">\
                    <input type="text" name="exp_empresa[]" placeholder="Empresa">\
                    <input type="text" name="exp_periodo[]" placeholder="Período (ex: 2019 - 2021)">\
                </div>\
                <label>Descrição</label>\
                <textarea name="exp_descricao[]" placeholder="Responsabilidades e realizações"></textarea>\
            </div>');
    }
    function makeFormacaoItem(){
        return $('\
            <div class="dynamic-item form-item">\
                <button type="button" class="remove">Remover</button>\
                <label>Curso</label>\
                <input type="text" name="for_curso[]" placeholder="Nome do curso">\
                <div class="row">\
                    <input type="text" name="for_instituicao[]" placeholder="Instituição">\
                    <input type="text" name="for_periodo[]" placeholder="Período">\
                </div>\
            </div>');
    }
    function makeCertItem(){
        return $('\
            <div class="dynamic-item cert-item">\
                <button type="button" class="remove">Remover</button>\
                <input type="text" name="cert_nome[]" placeholder="Nome do certificado / curso">\
            </div>');
    }

    $(function(){
        // Adicionar um item padrão em cada seção para facilitar
        $('#addExp').on('click', function(){ $('#experiencias').append(makeExperienceItem()); updatePreview(); });
        $('#addForm').on('click', function(){ $('#formacoes').append(makeFormacaoItem()); updatePreview(); });
        $('#addCert').on('click', function(){ $('#certificados').append(makeCertItem()); updatePreview(); });

        // Delegation para remover
        $(document).on('click', '.dynamic-item .remove', function(){ $(this).closest('.dynamic-item').remove(); updatePreview(); });

        // Limpar formulário
        $('#limpar').on('click', function(){ if(confirm('Limpar todos os campos do formulário?')){ $('#cvForm')[0].reset(); $('.list').empty(); $('#livePreview').html('Pré-visualização reiniciada.'); } });

        // Atualização de preview enquanto digita
        $('#cvForm').on('input change', 'input, textarea', updatePreview);

        // Baixar HTML do currículo gerado
        $('#downloadHtml').on('click', function(){
            var html = $('#generatedResume').prop('outerHTML');
            var blob = new Blob([ '<!doctype html><html><head><meta charset="utf-8"><title>Curriculo - '+ ( $('input[name="nome"]').val() || 'SemNome') +'</title></head><body>' + html + '</body></html>' ], {type: 'text/html'});
            var url = URL.createObjectURL(blob);
            var a = document.createElement('a'); a.href = url; a.download = ( $('input[name="nome"]').val() || 'curriculo') + '.html'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
        });

        // Cria um item inicial em cada lista para orientar o usuário
        $('#experiencias').append(makeExperienceItem());
        $('#formacoes').append(makeFormacaoItem());

        // Inicializa preview
        updatePreview();
    });

    function updatePreview(){
        // Gera uma pré-visualização simples sem enviar para o servidor
        var nome = $('input[name="nome"]').val() || 'Nome Sobrenome';
        var resumo = $('textarea[name="resumo"]').val() || '';
        var email = $('input[name="email"]').val() || '';
        var tel = $('input[name="telefone"]').val() || '';
        var end = $('input[name="endereco"]').val() || '';
        var html = '<header style="display:flex;gap:12px;align-items:center">'
            + '<div style="width:70px;height:70px;border-radius:8px;background:#e6eef9;display:flex;align-items:center;justify-content:center;font-weight:700">'+ (nome.charAt(0).toUpperCase()||'A') +'</div>'
            + '<div>'
            + '<div style="font-weight:700">'+ escapeHtml(nome) +'</div>'
            + '<div style="color:#6b7280;font-size:13px">'+ escapeHtml(resumo) +'</div>'
            + '<div style="color:#6b7280;font-size:13px">'+ escapeHtml(email) + (tel ? ' • ' + escapeHtml(tel) : '') + (end ? ' • ' + escapeHtml(end) : '') +'</div>'
            + '</div></header>';

        // Experiencias
        var expBlocks = '';
        $('.exp-item').each(function(){
            var t = $(this).find('input[name="exp_titulo[]"]').val();
            var c = $(this).find('input[name="exp_empresa[]"]').val();
            var p = $(this).find('input[name="exp_periodo[]"]').val();
            var d = $(this).find('textarea[name="exp_descricao[]"]').val();
            if(t||c||d){
                expBlocks += '<div style="margin-top:8px"><strong>'+ escapeHtml(t||c) + '</strong><div style="color:#6b7280;font-size:13px">'+ escapeHtml(c) + (p ? ' • ' + escapeHtml(p) : '') +'</div>' + (d? '<div style="margin-top:6px">'+ escapeHtml(d) +'</div>' : '') + '</div>';
            }
        });
        if(expBlocks) html += '<section style="margin-top:10px"><h4 style="margin:0 0 6px">Experiência</h4>' + expBlocks + '</section>';

        // Formacao
        var forBlocks = '';
        $('.form-item').each(function(){
            var c = $(this).find('input[name="for_curso[]"]').val();
            var i = $(this).find('input[name="for_instituicao[]"]').val();
            var p = $(this).find('input[name="for_periodo[]"]').val();
            if(c||i) forBlocks += '<div style="margin-top:6px"><strong>'+ escapeHtml(c) +'</strong><div style="color:#6b7280;font-size:13px">'+ escapeHtml(i) + (p? ' • ' + escapeHtml(p):'') +'</div></div>';
        });
        if(forBlocks) html += '<section style="margin-top:10px"><h4 style="margin:0 0 6px">Formação</h4>' + forBlocks + '</section>';

        // Certificados
        var certBlocks = '';
        $('.cert-item').each(function(){
            var c = $(this).find('input[name="cert_nome[]"]').val();
            if(c) certBlocks += '<li>'+ escapeHtml(c) +'</li>';
        });
        if(certBlocks) html += '<section style="margin-top:10px"><h4 style="margin:0 0 6px">Certificados</h4><ul style="margin:0">'+certBlocks+'</ul></section>';

        // Habilidades
        var hab = $('input[name="habilidades"]').val();
        if(hab){
            var items = hab.split(',').map(function(i){ return i.trim(); }).filter(Boolean);
            if(items.length){
                html += '<section style="margin-top:10px"><h4 style="margin:0 0 6px">Habilidades</h4>';
                items.forEach(function(it){ html += '<span style="display:inline-block;padding:6px 10px;border-radius:999px;background:#f1f5f9;margin:4px 4px 0 0;font-size:13px">'+ escapeHtml(it) +'</span>'; });
                html += '</section>';
            }
        }

        $('#livePreview').html(html);
    }

    function escapeHtml(s){
        if(!s) return '';
        return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#039;').replace(/\n/g,'<br>');
    }

})(jQuery);
</script>
</body>
</html>

