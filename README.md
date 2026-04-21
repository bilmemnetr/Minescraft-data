<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no">
<title>MinesCraft</title>
<link href="https://db.onlinewebfonts.com/c/6ab539c6fc2b21ff0b149b3d06d7f97c?family=Minecraft+Regular" rel="stylesheet">
<style>
@import url('https://db.onlinewebfonts.com/c/6ab539c6fc2b21ff0b149b3d06d7f97c?family=Minecraft+Regular');
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;font-family:"Minecraft Regular","Courier New",monospace !important;-webkit-font-smoothing:none;}
body{background:#000;overflow:hidden;width:100vw;height:100vh;}
canvas{display:block;image-rendering:pixelated;}
.screen{position:fixed;inset:0;display:none;flex-direction:column;align-items:center;z-index:10;overflow-y:auto;-webkit-overflow-scrolling:touch;}
.screen.active{display:flex;}
.mc-bg{background:transparent !important;position:relative;}
.mc-btn{
  display:block;width:300px;padding:11px 0;margin:4px auto;
  position:relative;cursor:pointer;border:none;outline:none;
  font-size:15px;font-weight:bold;
  color:#fff;text-shadow:1px 1px 0 #222,2px 2px 0 #111;
  background:#666;
  border-top:2px solid #999;border-left:2px solid #888;
  border-right:2px solid #333;border-bottom:2px solid #333;
  text-align:center;letter-spacing:0.5px;
}
.mc-btn:hover{background:#777;}
.mc-btn:active{background:#555;border-top-color:#333;border-left-color:#333;border-right-color:#888;border-bottom-color:#888;transform:translateY(1px);}
.mc-btn.green{background:#4a7a2f;border-top-color:#6a9a4f;border-left-color:#5a8a3f;border-right-color:#2a5a1f;border-bottom-color:#2a5a1f;}
.mc-btn.red{background:#7a2020;border-top-color:#aa4040;border-right-color:#4a1010;border-bottom-color:#4a1010;}
.mc-btn.blue{background:#1e3f7a;border-top-color:#3e5f9a;border-right-color:#0e1f5a;border-bottom-color:#0e1f5a;}
.mc-btn.sm{width:145px;font-size:13px;padding:9px 0;}
.mc-input{width:300px;padding:9px 10px;margin:3px auto;display:block;background:rgba(0,0,0,0.7);border:2px solid #888;color:#fff;font-size:14px;outline:none;}
.mc-input:focus{border-color:#ccc;}
.mc-panel{background:rgba(0,0,0,0.75);border:2px solid rgba(255,255,255,0.15);padding:16px;min-width:280px;max-width:92vw;}
#logo-img{display:flex;align-items:center;justify-content:center;width:100%;padding:8px 0;margin:20px 0 8px;text-align:center;}
.mc-title{color:#FFD700;font-size:18px;font-weight:bold;letter-spacing:1px;text-shadow:2px 2px 0 #7a6000,3px 3px 0 #4a3a00;margin:12px 0 8px;text-align:center;}
.sc{overflow-y:auto;max-height:70vh;width:100%;display:flex;flex-direction:column;align-items:center;padding-bottom:20px;}
/* HUD */
#hud{position:fixed;inset:0;pointer-events:none;z-index:6;display:none;}
#hearts{position:absolute;top:8px;left:8px;display:flex;gap:1px;}
#hunger{position:absolute;top:8px;right:90px;display:flex;gap:1px;}
#coins-hud{position:absolute;top:8px;right:8px;color:#FFD700;font-size:14px;text-shadow:1px 1px 0 #000;}
#crosshair{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);color:#fff;font-size:20px;text-shadow:1px 1px 0 #000;pointer-events:none;opacity:0.9;}
#xp-bar{position:absolute;bottom:52px;left:50%;transform:translateX(-50%);width:182px;height:5px;background:#000;border:1px solid #333;}
#xp-fill{height:100%;background:#80FF20;width:0%;}
#block-name{position:absolute;bottom:58px;left:50%;transform:translateX(-50%);color:#fff;font-size:12px;text-shadow:1px 1px 0 #000;opacity:0;}
#mode-label{position:absolute;top:30px;right:8px;color:#aaa;font-size:11px;}
#view-btn{position:absolute;top:6px;right:8px;background:rgba(0,0,0,0.6);border:2px solid rgba(255,255,255,0.3);color:#fff;font-size:11px;padding:4px 8px;cursor:pointer;pointer-events:all;z-index:10;}
/* HOTBAR */
#hotbar{position:absolute;bottom:4px;left:50%;transform:translateX(-50%);display:flex;align-items:center;pointer-events:all;}
.hb-slot{width:40px;height:40px;position:relative;display:flex;align-items:center;justify-content:center;cursor:pointer;}
.hb-slot img.slot-bg{position:absolute;inset:0;width:100%;height:100%;image-rendering:pixelated;}
.hb-slot img.slot-item{width:28px;height:28px;image-rendering:pixelated;position:relative;z-index:1;}
.hb-slot .slot-num{position:absolute;top:1px;left:3px;font-size:8px;color:#aaa;z-index:2;}
/* JOYSTICK */
#joy-wrap{position:fixed;bottom:16px;left:16px;width:130px;height:130px;z-index:7;display:none;}
#joy-base{position:absolute;inset:0;background-size:contain;background-repeat:no-repeat;background-position:center;}
#joy-knob{position:absolute;width:44px;height:44px;background-size:contain;background-repeat:no-repeat;background-position:center;top:50%;left:50%;transform:translate(-50%,-50%);}
#look-zone{position:fixed;bottom:0;right:0;width:55vw;height:55vw;max-height:260px;z-index:6;display:none;}
/* RIGHT BUTTONS */
#right-btns{position:fixed;right:10px;bottom:16px;display:none;flex-direction:column;gap:8px;z-index:8;}
.r-btn{width:68px;height:68px;background-size:contain;background-repeat:no-repeat;background-position:center;background-color:rgba(60,60,60,0.7);border:2px solid rgba(130,130,130,0.6);display:flex;align-items:flex-end;justify-content:center;padding-bottom:4px;cursor:pointer;user-select:none;color:#fff;font-size:10px;text-shadow:1px 1px 0 #000;}
.r-btn:active{background-color:rgba(90,90,90,0.9);}
#jump-btn{position:fixed;right:88px;bottom:16px;width:68px;height:68px;background-size:contain;background-repeat:no-repeat;background-position:center;background-color:rgba(60,60,60,0.7);border:2px solid rgba(130,130,130,0.6);color:transparent;display:none;align-items:center;justify-content:center;z-index:8;cursor:pointer;user-select:none;}
#jump-btn:active{background-color:rgba(90,90,90,0.9);}
#act-btns{display:none;}
/* CHAT */
#chat-wrap{position:fixed;bottom:56px;left:6px;width:min(360px,90vw);display:none;flex-direction:column;z-index:9;}
#chat-msgs{max-height:110px;overflow-y:auto;display:flex;flex-direction:column;gap:1px;margin-bottom:2px;}
.chat-line{background:rgba(0,0,0,0.55);color:#fff;font-size:12px;padding:2px 6px;word-break:break-all;}
#chat-inp-row{display:none;}
#chat-inp{width:100%;background:rgba(0,0,0,0.8);border:1px solid #888;color:#fff;font-size:13px;padding:4px 8px;outline:none;}
/* TOP BUTTONS */
#top-btns{position:absolute;top:6px;left:50%;transform:translateX(-50%);display:flex;gap:6px;pointer-events:all;z-index:10;}
.top-btn{background:rgba(0,0,0,0.6);border:2px solid rgba(255,255,255,0.3);color:#fff;font-size:12px;padding:5px 14px;cursor:pointer;text-shadow:1px 1px 0 #000;}
/* INGAME MENU */
#ig-menu{position:fixed;inset:0;background:rgba(0,0,0,0.65);display:none;align-items:center;justify-content:center;z-index:21;}
/* NOTIFICATIONS */
#notif{position:fixed;top:16px;left:50%;transform:translateX(-50%);background:rgba(0,0,0,0.85);color:#fff;padding:7px 18px;border:1px solid #888;font-size:13px;z-index:100;display:none;text-align:center;max-width:88vw;}
/* MODAL */
.modal{position:fixed;inset:0;background:rgba(0,0,0,0.75);display:none;align-items:center;justify-content:center;z-index:50;}
.modal.open{display:flex;}
.modal-box{background:#1a1a1a;border:2px solid #666;padding:18px;min-width:280px;max-width:92vw;max-height:90vh;overflow-y:auto;}
/* SKIN */
.skin-grid{display:flex;flex-wrap:wrap;justify-content:center;gap:6px;max-width:340px;}
.skin-card{display:flex;flex-direction:column;align-items:center;background:rgba(0,0,0,0.5);border:2px solid #555;padding:7px;cursor:pointer;width:90px;}
.skin-card:hover{border-color:#aaa;}.skin-card.owned{border-color:#4a8;}.skin-card.active{border-color:#FFD700;}
.skin-card canvas{width:40px;height:56px;image-rendering:pixelated;display:block;}
.skin-card .sn{color:#fff;font-size:10px;margin-top:3px;text-align:center;}.skin-card .sp{color:#FFD700;font-size:10px;}
/* TASKS */
.task-card{width:290px;background:rgba(0,0,0,0.45);border:1px solid #555;padding:8px 10px;margin:3px 0;}
.tbar{height:6px;background:#333;margin-top:4px;overflow:hidden;}.tbar-f{height:100%;background:#4CAF50;}
/* SETTINGS */
.set-row{display:flex;align-items:center;justify-content:space-between;width:290px;margin:5px 0;color:#ddd;font-size:13px;}
.tog{padding:3px 10px;background:#444;border:1px solid #777;color:#fff;cursor:pointer;font-size:12px;}.tog.on{background:#2a6a2a;border-color:#4a8a4a;}
.mc-sel{background:#222;color:#fff;border:1px solid #777;padding:3px 6px;}
/* SERVER */
.srv-card{width:290px;background:rgba(0,0,0,0.45);border:1px solid #555;padding:8px 12px;margin:3px 0;cursor:pointer;color:#fff;}
.srv-card:hover{border-color:#aaa;background:rgba(255,255,255,0.07);}
/* FRIENDS */
.friend-row{width:290px;display:flex;align-items:center;gap:8px;background:rgba(0,0,0,0.35);border:1px solid #444;padding:5px 8px;margin:2px 0;color:#ddd;font-size:13px;}
/* ADMIN */
#ai-chat{width:100%;height:180px;background:#000;border:1px solid #444;overflow-y:auto;padding:6px;font-size:12px;margin-bottom:6px;}
.ai-u{color:#0ff;}.ai-a{color:#0f0;}
/* INVENTORY */
#inv-screen{position:fixed;inset:0;background:rgba(0,0,0,0.75);display:none;align-items:center;justify-content:center;z-index:15;}
#inv-box{background:#222;border:3px solid #888;padding:12px;width:min(340px,94vw);}
.inv-title{color:#fff;font-size:14px;text-align:center;margin-bottom:8px;letter-spacing:2px;}
.inv-grid{display:flex;flex-wrap:wrap;gap:3px;justify-content:center;margin-bottom:8px;}
.inv-slot{width:40px;height:40px;background:#333;border:2px solid #666;display:flex;align-items:center;justify-content:center;cursor:pointer;position:relative;}
.inv-slot:hover{border-color:#aaa;}.inv-slot.selected{border-color:#FFD700;}
.inv-slot img{width:30px;height:30px;image-rendering:pixelated;}.inv-slot .qty{position:absolute;bottom:1px;right:2px;font-size:9px;color:#fff;}
/* SLIDESHOW */
#bg-slideshow{position:fixed;inset:0;z-index:0;overflow:hidden;pointer-events:none;}
.bg-slide{position:absolute;inset:0;background-size:cover;background-position:center;opacity:0;transition:opacity 1.5s ease;}
.bg-slide.active{opacity:1;}.bg-slide.pan-left{animation:bgPanL 20s linear forwards;}.bg-slide.pan-right{animation:bgPanR 20s linear forwards;}
@keyframes bgPanL{0%{background-position:0% center;}100%{background-position:20% center;}}
@keyframes bgPanR{0%{background-position:20% center;}100%{background-position:0% center;}}
#bg-overlay{position:fixed;inset:0;z-index:1;pointer-events:none;background:linear-gradient(180deg,rgba(0,0,0,0.3) 0%,rgba(0,0,0,0.1) 40%,rgba(0,0,0,0.5) 100%);}
.screen{z-index:2;}#notif{z-index:110;}.modal{z-index:50;}
#gc{display:none;position:fixed;top:0;left:0;width:100%;height:100%;z-index:3;image-rendering:pixelated;}
</style>
</head>
<body>
<div id="notif"></div>
<div id="bg-slideshow">
  <div class="bg-slide active pan-left" id="bgs0" style="background-image:url('data:image/jpeg;base64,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
