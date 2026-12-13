# 重力波啁啾模擬器（gravitational-waves）

雙黑洞／雙中子星旋近（inspiral）的重力波啁啾教學模擬：波形、時頻圖與 WebAudio 合成聲音。

**Live URL:** https://kavalan-whisky.github.io/gravitational-waves/

## Features
- 雙天體質量（1–100 M☉）、距離（對數）、播放時長控制；GW150914 類、GW170817 類等預設情境
- 真實公式計算：啁啾質量 ℳ=(m₁m₂)^(3/5)/(m₁+m₂)^(1/5)、牛頓階頻率演化 f(τ)、ḟ ∝ ℳ^(5/3) f^(11/3)、應變振幅 h≈4(Gℳ)^(5/3)(πf)^(2/3)/(c⁴D)、ISCO 頻率估計、自 20/30 Hz 至併合時間
- Canvas 應變波形 h(t)（解析相位）與時頻圖（spectrogram 示意）
- WebAudio 合成啁啾聲：逐樣本積分模型頻率，振幅依模型應變包絡
- 繁體中文、手機優先響應式、單檔零外部依賴

## Caveats（近似與限制）
- 牛頓階（0PN）旋近模型：不含併合、鈴振、自旋、潮汐與相對論修正，波形截斷於 ISCO 頻率估計
- 應變振幅為方向平均量級估計；聲音經放大、時間拉伸，音高上限 4000 Hz 截斷，非探測器錄音
- 所有數值為模型計算，非觀測資料；預設參數為公開事件約略值

## Local run
直接以瀏覽器開啟 `index.html` 即可（無需伺服器或網路）；或 `python3 -m http.server` 後開啟 localhost。
