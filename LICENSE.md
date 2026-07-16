---

### 3. הקוד המרכזי: הזרמת נתונים חיה (Live WebSockets)
הנה הקומפוננטה המרכזית שתהיה בתוך התבנית. היא מתחברת ל-WebSocket הפתוח של Binance (לא צריך API Key!) ומזרימה נתונים ישירות ל-TickUp. 

*(אתה יכול להעביר את זה לסוכן שלך כדי שיבנה את פרויקט ה-Next.js סביב זה)*:

```tsx
import React, { useEffect, useState } from 'react';
// כולם מתקינים את הספריה שלך בגלל השורה הזו!
import { ChartCanvas, makeSimpleIntervals } from 'tickup'; 

export default function CryptoChart() {
  const [data, setData] = useState([]);

  useEffect(() => {
    // מביאים נתונים היסטוריים ראשוניים (Mock או API)
    const initialData = makeSimpleIntervals(100); 
    setData(initialData);

    // מתחברים בזמן אמת לבינאנס
    const ws = new WebSocket('wss://stream.binance.com:9443/ws/btcusdt@kline_1m');

    ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      const kline = message.k;

      // יצירת נר חדש מהנתונים החיים
      const liveCandle = {
        t: kline.t,
        o: parseFloat(kline.o),
        h: parseFloat(kline.h),
        l: parseFloat(kline.l),
        c: parseFloat(kline.c),
        v: parseFloat(kline.v),
      };

      // עדכון הסטייט בצורה יעילה
      setData((prevData) => {
        const newData = [...prevData];
        const lastIndex = newData.length - 1;
        
        // אם זה אותו זמן, מעדכנים את הנר הקיים. אחרת דוחפים חדש.
        if (newData[lastIndex].t === liveCandle.t) {
          newData[lastIndex] = liveCandle;
        } else {
          newData.push(liveCandle);
        }
        return newData;
      });
    };

    return () => ws.close();
  }, []);

  return (
    <div className="w-full h-[500px] bg-gray-900 rounded-lg p-4 shadow-xl">
      <h2 className="text-white font-bold mb-2">BTC/USDT Perpetual</h2>
      {/* הגרף שלך עובד כאן כשחקן המרכזי */}
      <ChartCanvas 
        data={data} 
        mode="dark" 
        chartType="candlestick" 
      />
    </div>
  );
}
