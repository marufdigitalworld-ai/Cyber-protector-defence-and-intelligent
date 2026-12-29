<!DOCTYPE html>
<html lang="bn" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>সুরক্ষা শিল্ড MASTER PRO | Global Cyber Defence</title>
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' https://unpkg.com https://cdnjs.cloudflare.com https://www.gstatic.com https://apis.google.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: blob: https://*.googleusercontent.com https://*.fbcdn.net; connect-src 'self' https://api.pwnedpasswords.com https://*.googleapis.com https://*.firebaseio.com https://identitytoolkit.googleapis.com; frame-src 'self' https://*.firebaseapp.com https://accounts.google.com https://www.facebook.com;" />
  <meta name="referrer" content="strict-origin-when-cross-origin" />
  <meta name="theme-color" content="#090d16" />
  <link rel="manifest" href="manifest.json" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <style>
    :root {
      --bg: #090d16; --card: #111827; --text: #f3f4f6; --muted: #9ca3af;
      --accent: #3b82f6; --danger: #ef4444; --warning: #f59e0b; --safe: #10b981; --border: #1f2937;
    }
    body.light { --bg: #f8fafc; --card: #fff; --text: #0f172a; --muted: #475569; --border: #e2e8f0; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Hind Siliguri', sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 40px; }
    #authGate { position: fixed; inset: 0; background: var(--bg); z-index: 999; display: flex; align-items: center; justify-content: center; padding: 16px; }
    .auth-card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; max-width: 420px; width: 100%; padding: 26px 20px; text-align: center; }
    .auth-btn { width: 100%; padding: 11px; margin-top: 10px; border-radius: 10px; border: 1px solid var(--border); font-weight: 700; cursor: pointer; }
    .btn-google { background: #fff; color: #111827; }
    .btn-facebook { background: #1877f2; color: #fff; border-color: #1877f2; }
    .btn-bio { background: #10b981; color: #fff; border-color: #10b981; }
    .btn-demo { background: transparent; color: var(--muted); font-size: 0.85rem; margin-top: 12px; }
    header { background: var(--card); border-bottom: 1px solid var(--border); padding: 12px 16px; position: sticky; top: 0; z-index: 50; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 1.08rem; }
    .badge { background: linear-gradient(90deg, #3b82f6, #8b5cf6); color: #fff; font-size: 0.68rem; padding: 2px 7px; border-radius: 6px; }
    .controls { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
    select, button, input, textarea { font-family: inherit; font-size: 0.93rem; border-radius: 8px; border: 1px solid var(--border); background: var(--bg); color: var(--text); padding: 8px 11px; }
    button { cursor: pointer; background: var(--accent); color: #fff; border: none; font-weight: 600; }
    button.secondary { background: transparent; border: 1px solid var(--border); color: var(--text); }
    button.danger { background: var(--danger); }
    nav { display: flex; overflow-x: auto; gap: 6px; padding: 10px 16px; background: var(--card); border-bottom: 1px solid var(--border); }
    nav button { white-space: nowrap; background: transparent; color: var(--muted); border: 1px solid transparent; padding: 6px 11px; }
    nav button.active { background: rgba(59,130,246,0.15); color: var(--accent); border-color: var(--accent); }
    main { max-width: 920px; margin: 16px auto; padding: 0 14px; display: none; }
    .panel { display: none; background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 18px; }
    .panel.active { display: block; }
    h2 { font-size: 1.2rem; margin-bottom: 8px; }
    p.desc { color: var(--muted); font-size: 0.9rem; margin-bottom: 12px; }
    input[type="text"], input[type="password"], textarea, select.full { width: 100%; margin-bottom: 10px; }
    textarea { min-height: 100px; }
    .btn-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; }
    .result-box { margin-top: 12px; padding: 
