<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>King_Master169 · Miroir</title>
  <!-- Font Awesome (icônes) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    }

    body {
      background: #0f0f0f;
      color: #f1f1f1;
      display: flex;
      justify-content: center;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 1100px;
      width: 100%;
    }

    /* ===== HEADER / CHAÎNE ===== */
    .channel-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 1.5rem;
      background: #1a1a1a;
      padding: 1.8rem 2rem;
      border-radius: 28px;
      margin-bottom: 2rem;
      border: 1px solid #2a2a2a;
    }

    .channel-avatar {
      width: 100px;
      height: 100px;
      background: linear-gradient(145deg, #2b2b2b, #1f1f1f);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3.2rem;
      font-weight: 700;
      color: #ff0033;
      border: 3px solid #ff0033;
      box-shadow: 0 0 0 2px #2a2a2a;
      flex-shrink: 0;
    }

    .channel-info {
      flex: 1;
      min-width: 200px;
    }

    .channel-name {
      font-size: 2rem;
      font-weight: 700;
      letter-spacing: -0.5px;
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .channel-name i {
      color: #ff0033;
      font-size: 1.4rem;
    }

    .channel-handle {
      color: #aaa;
      font-size: 1rem;
      margin-top: 2px;
    }

    .channel-stats {
      display: flex;
      flex-wrap: wrap;
      gap: 1.8rem;
      margin-top: 0.6rem;
      font-size: 0.95rem;
      color: #b0b0b0;
    }

    .channel-stats span i {
      margin-right: 6px;
      color: #ff0033;
    }

    .channel-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      margin-top: 0.8rem;
    }

    .btn {
      background: #2a2a2a;
      border: none;
      padding: 0.5rem 1.2rem;
      border-radius: 30px;
      color: #eee;
      font-weight: 600;
      font-size: 0.9rem;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      cursor: default;
      border: 1px solid #3a3a3a;
    }

    .btn-primary {
      background: #ff0033;
      border-color: #ff0033;
      color: #fff;
    }

    .btn-outline {
      background: transparent;
      border: 1px solid #4a4a4a;
    }

    .btn i {
      font-size: 0.9rem;
    }

    /* ===== ADMIN PANEL ===== */
    .admin-panel {
      background: #1e1e1e;
      border-radius: 24px;
      padding: 1.5rem 2rem;
      margin-bottom: 2.5rem;
      border: 1px solid #2c2c2c;
      box-shadow: 0 8px 20px rgba(0,0,0,0.6);
    }

    .admin-panel h3 {
      font-size: 1.2rem;
      font-weight: 600;
      margin-bottom: 1.2rem;
      color: #ff8a8a;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .admin-panel h3 i {
      color: #ff0033;
    }

    .admin-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem;
      align-items: flex-end;
    }

    .admin-item {
      flex: 1 1 180px;
      min-width: 150px;
    }

    .admin-item label {
      display: block;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #aaa;
      margin-bottom: 4px;
    }

    .admin-item input {
      width: 100%;
      padding: 0.5rem 0.8rem;
      border-radius: 40px;
      border: 1px solid #3a3a3a;
      background: #121212;
      color: #f1f1f1;
      font-size: 0.9rem;
      transition: 0.2s;
    }

    .admin-item input:focus {
      outline: none;
      border-color: #ff0033;
      box-shadow: 0 0 0 2px rgba(255, 0, 51, 0.2);
    }

    .save-btn {
      background: #ff0033;
      border: none;
      padding: 0.5rem 1.8rem;
      border-radius: 40px;
      font-weight: 700;
      color: white;
      cursor: pointer;
      font-size: 0.9rem;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border: 1px solid #ff0033;
      transition: 0.2s;
      flex: 0 0 auto;
    }

    .save-btn:hover {
      background: #cc0029;
      border-color: #cc0029;
    }

    .save-btn i {
      font-size: 0.9rem;
    }

    /* ===== ONGLETS ===== */
    .tabs {
      display: flex;
      gap: 1.5rem;
      padding: 0 0.2rem 0.8rem 0.2rem;
      border-bottom: 1px solid #2a2a2a;
      margin-bottom: 1.8rem;
    }

    .tab {
      color: #888;
      font-weight: 600;
      font-size: 0.95rem;
      padding-bottom: 6px;
      border-bottom: 3px solid transparent;
      cursor: default;
    }

    .tab.active {
      color: #fff;
      border-bottom-color: #ff0033;
    }

    /* ===== GRILLE VIDÉOS ===== */
    .video-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 1.5rem;
      margin-bottom: 2.5rem;
    }

    .video-card {
      background: #181818;
      border-radius: 18px;
      overflow: hidden;
      border: 1px solid #262626;
      transition: 0.2s;
    }

    .video-card:hover {
      border-color: #3f3f3f;
      background: #1e1e1e;
    }

    .video-thumb {
      width: 100%;
      aspect-ratio: 16 / 9;
      background: #252525;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.4rem;
      color: #444;
      position: relative;
    }

    .video-thumb i {
      opacity: 0.3;
    }

    .video-thumb .badge {
      position: absolute;
      bottom: 8px;
      right: 8px;
      background: #0f0f0fcc;
      backdrop-filter: blur(2px);
      padding: 2px 10px;
      border-radius: 20px;
      font-size: 0.7rem;
      font-weight: 600;
      color: #ccc;
      border: 1px solid #3a3a3a;
    }

    .video-body {
      padding: 0.8rem 1rem 1rem;
    }

    .video-title {
      font-weight: 600;
      font-size: 0.95rem;
      line-height: 1.4;
      margin-bottom: 4px;
      color: #eee;
    }

    .video-meta {
      font-size: 0.8rem;
      color: #888;
      display: flex;
      gap: 12px;
    }

    .video-meta i {
      margin-right: 3px;
      color: #ff0033;
    }

    /* ===== SHORTS ===== */
    .shorts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
      gap: 1.2rem;
      margin: 1.8rem 0 2.5rem;
    }

    .short-card {
      background: #181818;
      border-radius: 20px;
      padding: 0.8rem 0.5rem 0.7rem;
      text-align: center;
      border: 1px solid #262626;
    }

    .short-card i {
      font-size: 2.2rem;
      color: #ff0033;
      opacity: 0.7;
      margin-bottom: 4px;
    }

    .short-card .short-title {
      font-size: 0.8rem;
      font-weight: 500;
      color: #ccc;
    }

    /* ===== FOOTER ===== */
    .footer-meta {
      margin-top: 3rem;
      padding-top: 1.5rem;
      border-top: 1px solid #262626;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      color: #666;
      font-size: 0.8rem;
    }

    .footer-meta i {
      color: #ff0033;
      margin: 0 4px;
    }

    /* responsive */
    @media (max-width: 600px) {
      .channel-header {
        flex-direction: column;
        align-items: flex-start;
      }
      .admin-grid {
        flex-direction: column;
      }
      .save-btn {
        width: 100%;
        justify-content: center;
      }
    }
  </style>
</head>
<body>
  <div class="container" id="app">

    <!-- ===== HEADER CHAÎNE ===== -->
    <div class="channel-header">
      <div class="channel-avatar">
        <i class="fas fa-crown"></i>
      </div>
      <div class="channel-info">
        <div class="channel-name">
          King_Master169 <i class="fas fa-check-circle" style="color:#ff0033; font-size:1.2rem;"></i>
        </div>
        <div class="channel-handle">@King_Master169 • 1,22 k abonnés • 115 vidéos</div>
        <div class="channel-stats">
          <span><i class="fas fa-eye"></i> 1,5k vues</span>
          <span><i class="fas fa-music"></i> Discord</span>
        </div>
        <div class="channel-actions">
          <span class="btn btn-primary"><i class="fas fa-bell"></i> S'abonner</span>
          <span class="btn btn-outline"><i class="fas fa-user-plus"></i> Personnaliser</span>
          <span class="btn btn-outline"><i class="fas fa-video"></i> Gérer</span>
        </div>
      </div>
    </div>

    <!-- ===== ADMIN PANEL (MODIFIABLE) ===== -->
    <div class="admin-panel">
      <h3><i class="fas fa-pen-fancy"></i> Panneau d'administration · liens & textes</h3>
      <div class="admin-grid">
        <div class="admin-item">
          <label><i class="fab fa-youtube"></i> Lien YouTube</label>
          <input type="url" id="youtubeLink" value="https://youtube.com/@King_Master169" placeholder="https://...">
        </div>
        <div class="admin-item">
          <label><i class="fab fa-discord"></i> Lien Discord</label>
          <input type="url" id="discordLink" value="https://discord.gg/kingmaster" placeholder="https://discord.gg/...">
        </div>
        <div class="admin-item">
          <label><i class="fas fa-tag"></i> Tag personnalisé</label>
          <input type="text" id="customTag" value="🎵 Discord" placeholder="🎵 Mon tag">
        </div>
        <button class="save-btn" id="saveAdminBtn"><i class="fas fa-save"></i> Sauvegarder</button>
      </div>
      <div style="margin-top: 0.8rem; font-size: 0.8rem; color: #888; border-top: 1px solid #2a2a2a; padding-top: 0.8rem;">
        <i class="fas fa-info-circle"></i> Modifiez les champs ci-dessus, puis cliquez sur Sauvegarder. Les liens seront mis à jour.
      </div>
    </div>

    <!-- ===== ONGLETS ===== -->
    <div class="tabs">
      <span class="tab active"><i class="fas fa-play"></i> Vidéos</span>
      <span class="tab"><i class="fas fa-bolt"></i> Shorts</span>
      <span class="tab"><i class="fas fa-newspaper"></i> Posts</span>
    </div>

    <!-- ===== GRILLE VIDÉOS (liens dynamiques) ===== -->
    <div class="video-grid" id="videoGrid">
      <!-- les données sont injectées via JS, mais on garde un fallback -->
    </div>

    <!-- ===== SHORTS ===== -->
    <div style="display: flex; align-items: center; gap: 12px; margin: 1.8rem 0 0.8rem;">
      <i class="fas fa-bolt" style="color:#ff0033;"></i>
      <span style="font-weight: 600; font-size: 1.2rem;">Shorts</span>
      <span style="color: #888; font-size: 0.8rem;">NEW</span>
    </div>
    <div class="shorts-grid" id="shortsGrid"></div>

    <!-- ===== FOOTER ===== -->
    <div class="footer-meta">
      <span><i class="fas fa-gamepad"></i> GEFORCE NOW · BLACK MYTH · PES 5</span>
      <span><i class="fas fa-edit"></i> modifiable via panneau admin</span>
    </div>
  </div>

  <script>
    (function() {
      // ---------- DONNÉES PAR DÉFAUT (modifiables) ----------
      let data = {
        youtubeLink: 'https://youtube.com/@King_Master169',
        discordLink: 'https://discord.gg/kingmaster',
        customTag: '🎵 Discord',
        videos: [
          { title: 'GEFORCE NOW · RTX ON', views: '1,2k vues', date: 'il y a 2 jours', badge: 'NEW' },
          { title: 'BLACK MYTH · WuKong', views: '3,4k vues', date: 'il y a 5 jours', badge: '' },
          { title: 'PES 5 · Légendes', views: '856 vues', date: 'il y a 1 semaine', badge: '' },
          { title: 'GEFORCE NOW · Test', views: '2,1k vues', date: 'il y a 3 jours', badge: 'NEW' },
        ],
        shorts: [
          { title: 'Black Myth #shorts' },
          { title: 'PES 5 buts' },
          { title: 'GFN quick' },
          { title: 'Discord live' },
        ]
      };

      // ---------- RÉFÉRENCES DOM ----------
      const videoGrid = document.getElementById('videoGrid');
      const shortsGrid = document.getElementById('shortsGrid');
      const youtubeInput = document.getElementById('youtubeLink');
      const discordInput = document.getElementById('discordLink');
      const customTagInput = document.getElementById('customTag');
      const saveBtn = document.getElementById('saveAdminBtn');

      // ---------- FONCTION RENDU ----------
      function renderAll() {
        // 1) Vidéos
        videoGrid.innerHTML = '';
        data.videos.forEach(v => {
          const card = document.createElement('div');
          card.className = 'video-card';
          card.innerHTML = `
            <div class="video-thumb">
              <i class="fas fa-play-circle"></i>
              ${v.badge ? `<span class="badge">${v.badge}</span>` : ''}
            </div>
            <div class="video-body">
              <div class="video-title">${v.title}</div>
              <div class="video-meta">
                <span><i class="fas fa-eye"></i> ${v.views}</span>
                <span><i class="fas fa-clock"></i> ${v.date}</span>
              </div>
            </div>
          `;
          // lien cliquable sur la carte (optionnel)
          card.style.cursor = 'pointer';
          card.addEventListener('click', () => {
            window.open(data.youtubeLink, '_blank');
          });
          videoGrid.appendChild(card);
        });

        // 2) Shorts
        shortsGrid.innerHTML = '';
        data.shorts.forEach(s => {
          const div = document.createElement('div');
          div.className = 'short-card';
          div.innerHTML = `
            <i class="fas fa-bolt"></i>
            <div class="short-title">${s.title}</div>
          `;
          div.style.cursor = 'pointer';
          div.addEventListener('click', () => {
            window.open(data.youtubeLink, '_blank');
          });
          shortsGrid.appendChild(div);
        });

        // 3) Mettre à jour le tag personnalisé dans le header
        const statSpan = document.querySelector('.channel-stats span:last-child');
        if (statSpan) {
          statSpan.innerHTML = `<i class="fas fa-music"></i> ${data.customTag}`;
        }

        // 4) Mettre à jour les champs admin (s'ils ont changé depuis l'extérieur)
        youtubeInput.value = data.youtubeLink;
        discordInput.value = data.discordLink;
        customTagInput.value = data.customTag;
      }

      // ---------- SAUVEGARDE (admin) ----------
      function saveFromAdmin() {
        const newYt = youtubeInput.value.trim() || 'https://youtube.com/@King_Master169';
        const newDisc = discordInput.value.trim() || 'https://discord.gg/kingmaster';
        const newTag = customTagInput.value.trim() || '🎵 Discord';

        data.youtubeLink = newYt;
        data.discordLink = newDisc;
        data.customTag = newTag;

        // (Optionnel) on peut aussi mettre à jour le lien dans les cartes via le rendu
        renderAll();

        // petit retour visuel
        saveBtn.innerHTML = '<i class="fas fa-check"></i> Sauvegardé !';
        setTimeout(() => {
          saveBtn.innerHTML = '<i class="fas fa-save"></i> Sauvegarder';
        }, 1500);
      }

      // ---------- INIT ----------
      renderAll();

      // Écouteur du bouton sauvegarder
      saveBtn.addEventListener('click', saveFromAdmin);

      // Sauvegarde aussi avec Entrée dans les inputs
      [youtubeInput, discordInput, customTagInput].forEach(input => {
        input.addEventListener('keypress', (e) => {
          if (e.key === 'Enter') {
            e.preventDefault();
            saveFromAdmin();
          }
        });
      });

      // petit plus: clic sur les onglets (juste pour le style)
      document.querySelectorAll('.tab').forEach(tab => {
        tab.addEventListener('click', function() {
          document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
          this.classList.add('active');
        });
      });

    })();
  </script>

</body>
</html>
