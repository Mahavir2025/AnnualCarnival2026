/* ============================================================
   Mahavir Classes – Annual Carnival 2026 Frame Generator
   ============================================================ */

/* ── State ── */
var state = {
  frame: 'participant',
  name: '',
  standard: '',
  dynamic: '',
  croppedDataUrl: null,
};

var cropper;

/* ============================================================
   FRAME CONFIG
   frame1.png / frame2.png / frame3.png must be in same folder.
   Each is 1080x1080 with transparent centre.
   Layer order:  1) photo  2) dark gradient  3) frame PNG  4) text
============================================================ */

var FRAME_CONFIG = {
  participant: {
    panelTitle:         '\u2756 Participant Details \u2756',
    dynamicLabel:       'Event / Activity Name (Optional)',
    dynamicPlaceholder: 'e.g. Science Quiz, Dance, Sports\u2026',
    showDynamic:        true,
    frameFile:          'frame1.png',
    accentColor:        '#FFD700',
    nameColors:         ['#FFF3A3','#FFD700','#C8970A'],
    stdColor:           'rgba(255,215,0,0.85)',
    tagColor:           'rgba(255,180,0,0.85)',
    subtitleColor:      'rgba(255,255,255,0.60)',
  },
  present: {
    panelTitle:         '\u2756 Attendance Details \u2756',
    dynamicLabel:       'Your Favourite Moment (Optional)',
    dynamicPlaceholder: 'e.g. Opening ceremony, Food stall\u2026',
    showDynamic:        true,
    frameFile:          'frame2.png',
    accentColor:        '#00E5FF',
    nameColors:         ['#A0FAFF','#00E5FF','#80FFFF'],
    stdColor:           'rgba(0,229,255,0.85)',
    tagColor:           'rgba(0,200,255,0.85)',
    subtitleColor:      'rgba(255,255,255,0.60)',
  },
  explorer: {
    panelTitle:         '\u2756 Explorer Details \u2756',
    dynamicLabel:       'What Did You Explore? (Optional)',
    dynamicPlaceholder: 'e.g. Art Zone, Innovation Hub\u2026',
    showDynamic:        true,
    frameFile:          'frame3.png',
    accentColor:        '#DA70D6',
    nameColors:         ['#F8C8FF','#DA70D6','#CC88FF'],
    stdColor:           'rgba(218,112,214,0.85)',
    tagColor:           'rgba(200,120,255,0.85)',
    subtitleColor:      'rgba(255,255,255,0.60)',
  },
};

/* ============================================================
   CANVAS HELPERS
============================================================ */

function drawGradientText(ctx, text, x, y, colors) {
  var grad = ctx.createLinearGradient(x - 220, 0, x + 220, 0);
  grad.addColorStop(0,   colors[0]);
  grad.addColorStop(0.5, colors[1]);
  grad.addColorStop(1,   colors[2] || colors[0]);
  ctx.fillStyle   = grad;
  ctx.shadowColor = colors[1];
  ctx.shadowBlur  = 22;
  ctx.fillText(text, x, y);
  ctx.shadowBlur  = 0;
}

function drawDivider(ctx, cx, y, halfW, color) {
  var grad = ctx.createLinearGradient(cx - halfW, 0, cx + halfW, 0);
  grad.addColorStop(0,   'transparent');
  grad.addColorStop(0.3, color);
  grad.addColorStop(0.7, color);
  grad.addColorStop(1,   'transparent');
  ctx.strokeStyle = grad;
  ctx.lineWidth   = 1.5;
  ctx.beginPath();
  ctx.moveTo(cx - halfW, y);
  ctx.lineTo(cx + halfW, y);
  ctx.stroke();
}

/* ============================================================
   MAIN DRAW FUNCTION
============================================================ */

function drawFrame(userImg, cfg, cb) {
  var canvas = document.getElementById('canvas');
  var ctx    = canvas.getContext('2d');
  var W = 1080, H = 1080;
  canvas.width  = W;
  canvas.height = H;

  /* 1. Photo fills canvas */
  ctx.drawImage(userImg, 0, 0, W, H);

  /* 2. Bottom gradient so text is readable */
  var btm = ctx.createLinearGradient(0, H * 0.50, 0, H);
  btm.addColorStop(0,   'rgba(0,0,0,0)');
  btm.addColorStop(0.38,'rgba(0,0,0,0.60)');
  btm.addColorStop(1,   'rgba(0,0,0,0.86)');
  ctx.fillStyle = btm;
  ctx.fillRect(0, 0, W, H);

  /* Thin top fade */
  var top = ctx.createLinearGradient(0, 0, 0, H * 0.16);
  top.addColorStop(0, 'rgba(0,0,0,0.40)');
  top.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = top;
  ctx.fillRect(0, 0, W, H);

  /* 3. Frame PNG overlay (transparent middle) */
  var frameImg  = new Image();
  frameImg.onload = function () {
    ctx.drawImage(frameImg, 0, 0, W, H);
    renderText(ctx, W, H, cfg, cb);
  };
  frameImg.onerror = function () {
    /* Frame file missing – still write text */
    renderText(ctx, W, H, cfg, cb);
  };
  frameImg.src = cfg.frameFile;
}

function renderText(ctx, W, H, cfg, cb) {
  ctx.textAlign = 'center';

  /*
   * Frame red banner sits approx y=775 to y=1080.
   * All text must be ABOVE y=760.
   *
   *   y = 650  Name  (large gradient)
   *   y = 670  thin divider
   *   y = 712  Standard
   *   y = 752  #hashtag  (just above red box)
   */

  /* Name */
  ctx.font = 'bold 72px "Cinzel Decorative", serif';
  drawGradientText(ctx, state.name, W / 2, 650, cfg.nameColors);

  /* Divider */
  drawDivider(ctx, W / 2, 670, 300, cfg.accentColor);

  /* Standard */
  if (state.standard) {
    ctx.font        = '600 30px "Cinzel", serif';
    ctx.fillStyle   = cfg.stdColor;
    ctx.shadowColor = cfg.accentColor;
    ctx.shadowBlur  = 10;
    ctx.fillText(state.standard, W / 2, 712);
    ctx.shadowBlur  = 0;
  }

  /* Hashtag */
  ctx.font        = '700 22px "Raleway", sans-serif';
  ctx.fillStyle   = cfg.tagColor;
  ctx.shadowColor = cfg.accentColor;
  ctx.shadowBlur  = 8;
  ctx.fillText('#MahavirCarnival2026', W / 2, 752);
  ctx.shadowBlur  = 0;

  cb(canvas.toDataURL('image/png'));
}

/* ============================================================
   GENERATE FINAL IMAGE
============================================================ */

function generateFinalImage() {
  var loadingOverlay = document.getElementById('loadingOverlay');
  loadingOverlay.style.display = 'flex';

  var cfg     = FRAME_CONFIG[state.frame];
  var userImg = new Image();

  userImg.onload = function () {
    drawFrame(userImg, cfg, function (dataUrl) {
      loadingOverlay.style.display = 'none';
      document.getElementById('previewImg').src              = dataUrl;
      document.getElementById('canvasPreview').style.display = 'block';
      document.getElementById('actionButtons').style.display = 'flex';
      shootConfetti();
      // Show Google Review button only for Star Explorer frame
      var reviewBtn = document.getElementById('googleReviewBtn');
      reviewBtn.style.display = (state.frame === 'explorer') ? 'block' : 'none';

      document.getElementById('downloadBtn').onclick = function () {
        var a      = document.createElement('a');
        a.download = 'MahavirClasses_Carnival2026.png';
        a.href     = dataUrl;
        a.click();
      };
    });
  };

  userImg.src = state.croppedDataUrl;
}

/* ============================================================
   UI HELPERS
============================================================ */

function show(id) {
  var el = document.getElementById(id);
  el.style.display   = '';
  el.style.animation = 'none';
  void el.offsetHeight;
  el.style.animation = 'fadeUp 0.5s ease both';
}

function hide(id) {
  document.getElementById(id).style.display = 'none';
}

function updateSteps(active) {
  for (var i = 1; i <= 4; i++) {
    var circle = document.getElementById('step' + i);
    var label  = document.getElementById('stepLabel' + i);
    circle.classList.remove('active', 'done');
    label.classList.remove('active');
    if      (i < active)   { circle.classList.add('done');   circle.textContent = '\u2713'; }
    else if (i === active) { circle.classList.add('active'); circle.textContent = i; label.classList.add('active'); }
    else                   { circle.textContent = i; }
  }
}

/* ============================================================
   GLOBAL NAVIGATION
============================================================ */

function selectFrame(card) {
  document.querySelectorAll('.frame-card').forEach(function (c) { c.classList.remove('selected'); });
  card.classList.add('selected');
  state.frame = card.dataset.frame;
}

function goToStep2() {
  if (!state.frame) { alert('Please select a frame type.'); return; }
  var cfg = FRAME_CONFIG[state.frame];
  document.getElementById('detailsTitle').textContent   = cfg.panelTitle;
  document.getElementById('dynamicLabel').textContent   = cfg.dynamicLabel;
  document.getElementById('dynamicInput').placeholder   = cfg.dynamicPlaceholder;
  document.getElementById('dynamicField').style.display = cfg.showDynamic ? '' : 'none';
  updateSteps(2);
  show('sectionDetails');
  hide('sectionFrame');
}

function goToStep3() {
  var name = document.getElementById('name').value.trim();
  if (!name) { alert('Please enter your name.'); return; }
  state.name     = name;
  state.standard = document.getElementById('standard').value;
  state.dynamic  = document.getElementById('dynamicInput').value.trim();
  updateSteps(3);
  show('sectionPhoto');
  hide('sectionDetails');
}

function triggerGenerate() {
  if (!state.croppedDataUrl) { alert('Please upload your photo first.'); return; }
  updateSteps(4);
  show('sectionResult');
  hide('sectionPhoto');
  generateFinalImage();
}

function goBack(toStep) {
  if (toStep === 1) { updateSteps(1); show('sectionFrame');   hide('sectionDetails'); }
  else              { updateSteps(2); show('sectionDetails'); hide('sectionPhoto');   }
}

function startOver() {
  state.frame          = 'participant';
  state.croppedDataUrl = null;
  document.getElementById('name').value         = '';
  document.getElementById('standard').value     = '';
  document.getElementById('dynamicInput').value = '';
  document.getElementById('photoPreviewBox').style.display = 'none';
  document.getElementById('canvasPreview').style.display   = 'none';
  document.getElementById('actionButtons').style.display   = 'none';
  document.querySelectorAll('.frame-card').forEach(function (c) { c.classList.remove('selected'); });
  document.querySelector('.frame-card[data-frame="participant"]').classList.add('selected');
  document.querySelector('.upload-area').innerHTML =
    '<div class="upload-icon">\uD83D\uDCF8</div>' +
    '<div class="upload-text">Tap to upload your photo<br>' +
    '<small style="color:rgba(255,255,255,0.3)">Best in square format</small></div>';
  updateSteps(1);
  show('sectionFrame');
  hide('sectionResult');
}

/* ============================================================
   CONFETTI
============================================================ */

function shootConfetti() {
  var colors = ['#FFD700','#FF6B00','#00E5FF','#DA70D6','#ffffff','#FFA500'];
  for (var i = 0; i < 45; i++) {
    (function () {
      var el = document.createElement('div');
      el.className = 'confetti-piece';
      el.style.cssText = [
        'left:'              + (Math.random() * 100) + 'vw',
        'background:'        + colors[Math.floor(Math.random() * colors.length)],
        'width:'             + (6 + Math.random() * 8) + 'px',
        'height:'            + (6 + Math.random() * 8) + 'px',
        'border-radius:'     + (Math.random() > 0.5 ? '50%' : '2px'),
        'animation-duration:'+ (2 + Math.random() * 2) + 's',
        'animation-delay:'   + (Math.random() * 0.8) + 's',
      ].join(';');
      document.body.appendChild(el);
      setTimeout(function () { el.remove(); }, 4500);
    }());
  }
}

/* ============================================================
   INIT — crop modal
============================================================ */

document.addEventListener('DOMContentLoaded', function () {
  var imageInput = document.getElementById('imageInput');
  var cropModal  = document.getElementById('cropModal');
  var cropImage  = document.getElementById('cropImage');
  var cropDone   = document.getElementById('cropDone');

  imageInput.addEventListener('change', function (e) {
    var file = e.target.files[0];
    if (!file) return;
    var reader = new FileReader();
    reader.onload = function () {
      cropImage.src = reader.result;
      if (cropper) { cropper.destroy(); cropper = null; }
      cropModal.style.display = 'flex';
      cropImage.onload = function () {
        cropper = new Cropper(cropImage, {
          aspectRatio:  1,
          viewMode:     1,
          autoCropArea: 0.95,
          responsive:   true,
          background:   false,
        });
      };
    };
    reader.readAsDataURL(file);
  });

  cropDone.addEventListener('click', function () {
    if (!cropper) return;
    var cropped          = cropper.getCroppedCanvas({ width: 1080, height: 1080 });
    state.croppedDataUrl = cropped.toDataURL('image/png');
    cropper.destroy(); cropper = null;
    cropModal.style.display = 'none';

    document.getElementById('photoPreviewBox').style.display = 'block';
    document.getElementById('photoPreviewImg').src           = state.croppedDataUrl;

    document.querySelector('.upload-area').innerHTML =
      '<div class="upload-icon">\u2705</div>' +
      '<div class="upload-text">Photo ready! Tap to change</div>';
  });
});
