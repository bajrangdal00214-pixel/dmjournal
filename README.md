[dm_journal (1).tsx](https://github.com/user-attachments/files/36195240/dm_journal.1.tsx)
import React, { useState, useEffect, useMemo, useRef } from 'react';
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from 'recharts';
import { Target, TrendingUp, TrendingDown, Trash2, Link as LinkIcon, Calendar, Download, Upload, X, BookOpen, Clock, Bot, Settings, AlertTriangle, ListChecks, Plus, ExternalLink, Activity } from 'lucide-react';

// --- Shared Tailwind Classes for iOS Glassmorphism ---
const glassCard = "bg-white/70 backdrop-blur-2xl border border-white/60 shadow-[0_8px_30px_rgb(0,0,0,0.04)] rounded-3xl";
const glassInput = "w-full bg-white/50 backdrop-blur-md border border-white/50 text-slate-900 text-sm rounded-2xl p-3 outline-none focus:ring-2 focus:ring-blue-400/50 focus:bg-white/80 transition-all shadow-sm";
const glassButtonPrimary = "px-5 py-3 bg-slate-900/90 backdrop-blur-md text-white text-sm font-bold rounded-2xl hover:bg-slate-800 transition-colors shadow-md flex items-center justify-center gap-2";
const glassButtonSecondary = "px-4 py-2 bg-white/50 hover:bg-white/80 backdrop-blur-md border border-white/60 text-slate-800 text-xs font-bold uppercase tracking-wider rounded-2xl transition-all shadow-sm flex items-center justify-center gap-2";
const labelClass = "block mb-1.5 text-xs font-bold text-slate-700 uppercase tracking-wide ml-1";

export default function TradingJournalApp() {
  // --- Global State & LocalStorage ---
  const [hasCompletedSetup, setHasCompletedSetup] = useState(() => {
    return localStorage.getItem('dm_journal_setup_complete') === 'true';
  });
  const [isSettingsModalOpen, setIsSettingsModalOpen] = useState(false);

  const [trades, setTrades] = useState(() => {
    const saved = localStorage.getItem('dm_journal_trades');
    return saved ? JSON.parse(saved) : [];
  });
  
  const [reviews, setReviews] = useState(() => {
    const saved = localStorage.getItem('dm_journal_reviews');
    return saved ? JSON.parse(saved) : [];
  });

  const [rules, setRules] = useState(() => {
    const saved = localStorage.getItem('dm_journal_rules');
    return saved ? JSON.parse(saved) : [
      { id: '1', text: 'Never risk more than 1% per trade.' },
      { id: '2', text: 'Only trade during active session hours (London/NY).' }
    ];
  });

  const [accountSize, setAccountSize] = useState(() => {
    const saved = localStorage.getItem('dm_journal_account_size');
    return saved ? parseFloat(saved) : 100000;
  });

  const [drawdownLimit, setDrawdownLimit] = useState(() => {
    const saved = localStorage.getItem('dm_journal_drawdown_limit');
    return saved ? parseFloat(saved) : 1.0;
  });

  const [tempAccountSize, setTempAccountSize] = useState(accountSize);
  const [tempDrawdown, setTempDrawdown] = useState(drawdownLimit);

  const [selectedDate, setSelectedDate] = useState(null);
  const [activeTab, setActiveTab] = useState('ledger'); 
  const [analysisFilter, setAnalysisFilter] = useState('All'); 
  const fileInputRef = useRef(null);

  // --- Periodic Review Modal State ---
  const [activePrompt, setActivePrompt] = useState(null);
  const [reviewText, setReviewText] = useState("");
  const [newRuleText, setNewRuleText] = useState("");

  // Persist State Changes
  useEffect(() => { localStorage.setItem('dm_journal_trades', JSON.stringify(trades)); }, [trades]);
  useEffect(() => { localStorage.setItem('dm_journal_reviews', JSON.stringify(reviews)); }, [reviews]);
  useEffect(() => { localStorage.setItem('dm_journal_rules', JSON.stringify(rules)); }, [rules]);
  useEffect(() => { localStorage.setItem('dm_journal_account_size', accountSize.toString()); }, [accountSize]);
  useEffect(() => { localStorage.setItem('dm_journal_drawdown_limit', drawdownLimit.toString()); }, [drawdownLimit]);

  const maxDailyLossAllowed = accountSize * (drawdownLimit / 100);

  const handleCompleteSetup = (size, drawdown) => {
    setAccountSize(size);
    setDrawdownLimit(drawdown);
    setHasCompletedSetup(true);
    localStorage.setItem('dm_journal_setup_complete', 'true');
  };

  const handleSaveSettings = () => {
    setAccountSize(tempAccountSize);
    setDrawdownLimit(tempDrawdown);
    setIsSettingsModalOpen(false);
  };

  // --- Strict Date Logic for Reviews ---
  const today = new Date();
  const dateStr = today.toISOString().split('T')[0];
  
  const isYearEnd = today.getMonth() === 11 && today.getDate() === 31;
  const isMonthEnd = new Date(today.getFullYear(), today.getMonth() + 1, 0).getDate() === today.getDate();
  const isWeekend = today.getDay() === 0 || today.getDay() === 6;

  let todayReviewType = null;
  if (isYearEnd) todayReviewType = 'Yearly';
  else if (isMonthEnd) todayReviewType = 'Monthly';
  else if (isWeekend) todayReviewType = 'Weekly';

  useEffect(() => {
    if (todayReviewType) {
      const prompted = JSON.parse(localStorage.getItem('dm_journal_last_prompted')) || {};
      if (prompted[todayReviewType] !== dateStr) {
        setActivePrompt({ type: todayReviewType, dateStr });
      }
    }
  }, [todayReviewType, dateStr]);

  const handleSaveReview = () => {
    if (!reviewText.trim()) return;
    const newReview = { id: Date.now().toString(), type: activePrompt.type, date: activePrompt.dateStr, content: reviewText };
    setReviews(prev => [newReview, ...prev]);
    const prompted = JSON.parse(localStorage.getItem('dm_journal_last_prompted')) || {};
    prompted[activePrompt.type] = activePrompt.dateStr;
    localStorage.setItem('dm_journal_last_prompted', JSON.stringify(prompted));
    setActivePrompt(null);
    setReviewText("");
  };

  const handleSkipReview = () => {
    const prompted = JSON.parse(localStorage.getItem('dm_journal_last_prompted')) || {};
    prompted[activePrompt.type] = activePrompt.dateStr;
    localStorage.setItem('dm_journal_last_prompted', JSON.stringify(prompted));
    setActivePrompt(null);
    setReviewText("");
  };

  const handleDeleteReview = (id) => {
    if(window.confirm("Delete this analysis note?")) {
      setReviews(prev => prev.filter(r => r.id !== id));
    }
  };

  // --- Backup Functions ---
  const handleExport = () => {
    const exportData = { trades, reviews, rules };
    const dataStr = JSON.stringify(exportData, null, 2);
    const dataUri = 'data:application/json;charset=utf-8,'+ encodeURIComponent(dataStr);
    const exportFileDefaultName = `dm_journal_backup_${new Date().toISOString().split('T')[0]}.json`;
    const linkElement = document.createElement('a');
    linkElement.setAttribute('href', dataUri);
    linkElement.setAttribute('download', exportFileDefaultName);
    linkElement.click();
  };

  const handleImport = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (event) => {
      try {
        const importedData = JSON.parse(event.target.result);
        if (importedData.trades && Array.isArray(importedData.trades)) {
          setTrades(importedData.trades);
          setReviews(importedData.reviews || []);
          setRules(importedData.rules || []);
        } else if (Array.isArray(importedData)) { 
          setTrades(importedData);
        } else {
          alert("Invalid backup file format.");
        }
      } catch (err) {
        alert("Error reading backup file.");
      }
    };
    reader.readAsText(file);
  };

  const handleDeleteTrade = (id) => {
    if(window.confirm("Delete this execution?")) {
      setTrades(prev => prev.filter(t => t.id !== id));
    }
  };

  const handleAddRule = (e) => {
    e.preventDefault();
    if (!newRuleText.trim()) return;
    setRules(prev => [...prev, { id: Date.now().toString(), text: newRuleText }]);
    setNewRuleText("");
  };

  const handleDeleteRule = (id) => {
    setRules(prev => prev.filter(r => r.id !== id));
  };

  // --- AI Export Function ---
  const handleExportForAI = (timeframe) => {
    const now = new Date();
    let cutoffDate = new Date();
    
    let days = 7;
    if (timeframe === 'weekly') days = 7;
    else if (timeframe === 'monthly') days = 30;
    else if (timeframe === 'yearly') days = 365;
    
    cutoffDate.setDate(now.getDate() - days);
    
    const filteredTrades = trades.filter(t => new Date(t.date) >= cutoffDate);
    const filteredReviews = reviews.filter(r => new Date(r.date) >= cutoffDate);
    
    let aiText = `=== TRADING JOURNAL AI ANALYSIS REQUEST ===\n`;
    aiText += `Timeframe: ${timeframe.toUpperCase()} (Last ${days} days)\n`;
    aiText += `Account Size: $${accountSize}\n\n`;
    
    aiText += `--- EXECUTIONS ---\n`;
    if (filteredTrades.length === 0) {
      aiText += `No trades recorded in this period.\n`;
    } else {
      filteredTrades.forEach((t, i) => {
        aiText += `[${i+1}] Date: ${t.date} | Asset: ${t.asset} | Bias: ${t.bias} | Dir: ${t.direction}\n`;
        aiText += `    PnL: $${t.pnl} | R:R: 1:${t.rr || 'N/A'} | Emotion: ${t.emotion} | Execution: ${t.execution}\n`;
        aiText += `    Reason/Setup: ${t.reason || 'None'}\n`;
        aiText += `    Lesson: ${t.lesson || 'None'}\n`;
        aiText += `    Future Action: ${t.futureAction || 'None'}\n\n`;
      });
    }
    
    aiText += `\n--- PERIODIC REVIEWS & NOTES ---\n`;
    if (filteredReviews.length === 0) {
      aiText += `No reviews recorded in this period.\n`;
    } else {
      filteredReviews.forEach((r) => {
        aiText += `[${r.date} - ${r.type}]\n${r.content}\n\n`;
      });
    }
    
    aiText += `\n=== AI PROMPT ===\n`;
    aiText += `Please act as a professional trading psychologist and performance analyst. Analyze my trading data and periodic reviews above. Focus on identifying:\n`;
    aiText += `1. Psychological patterns and how my emotional state correlates with profitability.\n`;
    aiText += `2. My performance strengths and weaknesses across different assets and directions.\n`;
    aiText += `3. Give me 3 actionable steps for the upcoming period to improve my edge and minimize unforced errors based strictly on the data and lessons provided.\n`;
    
    const dataUri = 'data:text/plain;charset=utf-8,'+ encodeURIComponent(aiText);
    const exportFileDefaultName = `dm_journal_ai_${timeframe}_${now.toISOString().split('T')[0]}.txt`;
    const linkElement = document.createElement('a');
    linkElement.setAttribute('href', dataUri);
    linkElement.setAttribute('download', exportFileDefaultName);
    linkElement.click();
  };

  // --- Derived Metrics ---
  const metrics = useMemo(() => {
    if (!trades.length) return { totalPnL: 0, winRate: 0, todayLoss: 0, totalTrades: 0, profitFactor: 0, avgRR: 0, streakText: 'None', streakColor: 'text-slate-500', longestWinStreak: 0, longestLossStreak: 0 };

    let pnlSum = 0, wins = 0, currentDayLoss = 0, grossProfit = 0, grossLoss = 0, rrSum = 0, rrCount = 0;
    const todayStr = new Date().toISOString().split('T')[0];

    trades.forEach(trade => {
      const pnl = parseFloat(trade.pnl) || 0;
      pnlSum += pnl;
      if (pnl > 0) { wins++; grossProfit += pnl; } 
      else if (pnl < 0) { grossLoss += Math.abs(pnl); }
      if (trade.date === todayStr && pnl < 0) currentDayLoss += Math.abs(pnl);
      if (trade.rr && !isNaN(parseFloat(trade.rr))) { rrSum += parseFloat(trade.rr); rrCount++; }
    });
    
    let currentStreak = 0, streakType = null;
    const sortedForStreak = [...trades].sort((a, b) => new Date(b.date) - new Date(a.date) || b.id - a.id);
    
    // Calculate Longest Streaks (chronological)
    let longestWin = 0, longestLoss = 0, tempWin = 0, tempLoss = 0;
    const chronologicalTrades = [...trades].sort((a, b) => new Date(a.date) - new Date(b.date) || a.id - b.id);
    chronologicalTrades.forEach(t => {
      const p = parseFloat(t.pnl) || 0;
      if (p > 0) { tempWin++; tempLoss = 0; if (tempWin > longestWin) longestWin = tempWin; } 
      else if (p < 0) { tempLoss++; tempWin = 0; if (tempLoss > longestLoss) longestLoss = tempLoss; } 
      else { tempWin = 0; tempLoss = 0; }
    });

    for (let i = 0; i < sortedForStreak.length; i++) {
      const pnl = parseFloat(sortedForStreak[i].pnl) || 0;
      if (pnl === 0) continue; 
      const type = pnl > 0 ? 'win' : 'loss';
      if (streakType === null) { streakType = type; currentStreak = 1; } 
      else if (streakType === type) { currentStreak++; } 
      else { break; }
    }
    
    const sText = currentStreak > 0 ? `${currentStreak} ${streakType === 'win' ? 'Win' : 'Loss'}${currentStreak > 1 ? 's' : ''}` : 'None';
    const sColor = streakType === 'win' ? 'text-emerald-600' : (streakType === 'loss' ? 'text-rose-600' : 'text-slate-900');

    return {
      totalPnL: pnlSum,
      winRate: ((wins / trades.length) * 100).toFixed(1),
      todayLoss: currentDayLoss,
      totalTrades: trades.length,
      profitFactor: grossLoss > 0 ? (grossProfit / grossLoss).toFixed(2) : (grossProfit > 0 ? '∞' : '0.00'),
      avgRR: rrCount > 0 ? (rrSum / rrCount).toFixed(2) : '0.00',
      streakText: sText,
      streakColor: sColor,
      longestWinStreak: longestWin,
      longestLossStreak: longestLoss
    };
  }, [trades]);

  const filteredTrades = useMemo(() => {
    if (!selectedDate) return trades;
    return trades.filter(trade => trade.date === selectedDate);
  }, [trades, selectedDate]);

  const chartData = useMemo(() => {
    if (!trades.length) return [];
    const sortedTrades = [...trades].sort((a, b) => new Date(a.date) - new Date(b.date));
    let cumulative = accountSize;
    const data = [{ date: 'Start', balance: cumulative }];
    
    const dailyPnL = {};
    sortedTrades.forEach(t => {
      if (!dailyPnL[t.date]) dailyPnL[t.date] = 0;
      dailyPnL[t.date] += parseFloat(t.pnl) || 0;
    });
    
    Object.keys(dailyPnL).forEach(date => {
      cumulative += dailyPnL[date];
      data.push({ date, balance: cumulative });
    });
    return data;
  }, [trades, accountSize]);

  if (!hasCompletedSetup) {
    return <OnboardingScreen onComplete={handleCompleteSetup} />;
  }

  return (
    <div className="min-h-screen text-slate-800 font-sans pb-12 relative z-0 overflow-x-hidden">
      {/* Background iOS Orbs */}
      <div className="fixed inset-0 z-[-1] bg-slate-50/50">
        <div className="absolute top-[-10%] left-[-10%] w-[40rem] h-[40rem] bg-blue-400/20 rounded-full blur-3xl mix-blend-multiply"></div>
        <div className="absolute bottom-[-10%] right-[-10%] w-[40rem] h-[40rem] bg-purple-400/20 rounded-full blur-3xl mix-blend-multiply"></div>
        <div className="absolute top-[30%] right-[20%] w-[30rem] h-[30rem] bg-pink-400/20 rounded-full blur-3xl mix-blend-multiply"></div>
      </div>

      {/* Settings Modal */}
      {isSettingsModalOpen && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/20 backdrop-blur-md px-4">
          <div className={`${glassCard} w-full max-w-md overflow-hidden bg-white/80`}>
            <div className="px-6 py-4 border-b border-white/60 flex justify-between items-center">
              <h2 className="text-lg font-bold text-slate-900 flex items-center gap-2">
                <Settings size={18} className="text-slate-700" /> 
                Account Settings
              </h2>
              <button onClick={() => setIsSettingsModalOpen(false)} className="text-slate-400 hover:text-slate-700 transition-colors p-1 bg-white/50 rounded-full">
                <X size={20} />
              </button>
            </div>
            <div className="p-6 space-y-5">
              <div className="bg-amber-100/50 backdrop-blur-sm border border-amber-200/50 p-4 rounded-2xl flex gap-3 text-amber-800">
                <AlertTriangle size={20} className="shrink-0 mt-0.5" />
                <div className="text-sm">
                  <strong className="block font-bold mb-1">Warning!</strong>
                  Changing these values will recalculate your historical Equity Curve and Max Daily Drawdown metrics based on the new baseline.
                </div>
              </div>
              
              <div className="space-y-4">
                <div>
                  <label className={labelClass}>Account Size</label>
                  <select value={tempAccountSize} onChange={(e) => setTempAccountSize(Number(e.target.value))} className={glassInput}>
                    <option value="5000">$5,000</option>
                    <option value="10000">$10,000</option>
                    <option value="25000">$25,000</option>
                    <option value="50000">$50,000</option>
                    <option value="100000">$100,000</option>
                    <option value="200000">$200,000</option>
                  </select>
                </div>
                <div>
                  <label className={labelClass}>Daily Drawdown Limit</label>
                  <select value={tempDrawdown} onChange={(e) => setTempDrawdown(Number(e.target.value))} className={glassInput}>
                    <option value="0.5">0.5%</option>
                    <option value="1">1.0%</option>
                    <option value="1.5">1.5%</option>
                    <option value="2">2.0%</option>
                  </select>
                </div>
              </div>
              <div className="flex justify-end gap-3 pt-4 border-t border-white/60">
                <button onClick={() => setIsSettingsModalOpen(false)} className={glassButtonSecondary}>Cancel</button>
                <button onClick={handleSaveSettings} className={glassButtonPrimary}>Update Settings</button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Modal Overlay for Periodic Analysis */}
      {activePrompt && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/20 backdrop-blur-md px-4">
          <div className={`${glassCard} w-full max-w-xl overflow-hidden bg-white/80`}>
            <div className="px-6 py-4 border-b border-white/60 flex justify-between items-center">
              <h2 className="text-lg font-bold text-slate-900 flex items-center gap-2">
                <BookOpen size={18} className="text-slate-700" /> 
                {activePrompt.type} Review & Analysis
              </h2>
              <button onClick={() => setActivePrompt(null)} className="text-slate-400 hover:text-slate-700 transition-colors p-1 bg-white/50 rounded-full">
                <X size={20} />
              </button>
            </div>
            <div className="p-6 space-y-4">
              <p className="text-sm text-slate-600">
                It's time for your <strong>{activePrompt.type}</strong> check-in. Review your recent trades, journal your mental state, and set rules for the upcoming period.
              </p>
              <textarea 
                value={reviewText}
                onChange={(e) => setReviewText(e.target.value)}
                placeholder={`Write your ${activePrompt.type.toLowerCase()} notes here... What worked? What didn't?`}
                className={`${glassInput} h-40 resize-none`}
              ></textarea>
              <div className="flex justify-end gap-3 pt-2">
                <button onClick={handleSkipReview} className={glassButtonSecondary}>Skip for now</button>
                <button onClick={handleSaveReview} className={glassButtonPrimary}>Save Analysis</button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* Header (Glass) */}
      <header className="bg-white/60 backdrop-blur-2xl border-b border-white/40 sticky top-0 z-40 shadow-sm">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
          <div className="flex items-center gap-3">
            <div className="p-2 bg-white/50 rounded-2xl shadow-sm border border-white/60">
              <Target size={24} className="text-slate-800" />
            </div>
            <div>
              <h1 className="text-xl font-bold text-slate-900 tracking-tight">dm journal</h1>
              <p className="text-[10px] text-slate-500 uppercase tracking-widest font-semibold">Offline Execution Terminal</p>
            </div>
          </div>
          
          <div className="flex flex-wrap items-center gap-4">
            <div className="flex items-center gap-4 bg-white/50 backdrop-blur-md px-5 py-2 rounded-2xl border border-white/60 shadow-sm">
              <div className="flex flex-col">
                <label className="text-[10px] uppercase text-slate-500 font-bold">Account Size</label>
                <span className="text-sm font-bold text-slate-900">${accountSize.toLocaleString()}</span>
              </div>
              <div className="w-px h-8 bg-slate-300/50"></div>
              <div className="flex flex-col">
                <label className="text-[10px] uppercase text-slate-500 font-bold">Max Daily DD</label>
                <span className="text-sm font-bold text-slate-900">{drawdownLimit}%</span>
              </div>
              <div className="w-px h-8 bg-slate-300/50"></div>
              <button onClick={() => { setTempAccountSize(accountSize); setTempDrawdown(drawdownLimit); setIsSettingsModalOpen(true); }} className="text-slate-400 hover:text-slate-900 transition-colors p-1" title="Edit Settings">
                <Settings size={18} />
              </button>
            </div>

            <div className="flex items-center gap-2">
              <button onClick={handleExport} className="flex items-center px-4 py-2 text-xs font-bold uppercase tracking-wider text-slate-700 bg-white/50 backdrop-blur-md border border-white/60 rounded-2xl hover:bg-white/80 transition-all shadow-sm">
                <Download size={14} className="mr-2" /> Export
              </button>
              <button onClick={() => fileInputRef.current.click()} className="flex items-center px-4 py-2 text-xs font-bold uppercase tracking-wider text-slate-700 bg-white/50 backdrop-blur-md border border-white/60 rounded-2xl hover:bg-white/80 transition-all shadow-sm">
                <Upload size={14} className="mr-2" /> Import
              </button>
              <input type="file" accept=".json" ref={fileInputRef} onChange={handleImport} className="hidden" />
            </div>
          </div>
        </div>
      </header>

      {/* Main Layout */}
      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-8 grid grid-cols-1 lg:grid-cols-12 gap-8">
        
        {/* Left Column */}
        <div className="lg:col-span-4 space-y-6">
          <div className="grid grid-cols-2 gap-4">
            <div className={`${glassCard} p-5 col-span-2 md:col-span-1`}>
              <div className="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2">Net PnL</div>
              <div className={`text-2xl font-bold ${metrics.totalPnL >= 0 ? 'text-emerald-600' : 'text-rose-600'} flex items-center gap-2`}>
                {metrics.totalPnL >= 0 ? <TrendingUp size={20} /> : <TrendingDown size={20} />}
                ${metrics.totalPnL.toFixed(2)}
              </div>
            </div>
            
            <div className={`${glassCard} p-5`}>
              <div className="text-xs text-slate-500 font-bold uppercase tracking-wider mb-2">Win Rate</div>
              <div className="text-2xl font-bold text-slate-900">
                {metrics.winRate}% <span className="text-xs text-slate-400 font-normal">({metrics.totalTrades} trds)</span>
              </div>
            </div>

            <div className={`${glassCard} p-4 flex flex-col justify-center`}>
               <div className="text-[10px] text-slate-500 font-bold uppercase tracking-wider mb-1">Profit Factor</div>
               <div className="text-lg font-bold text-slate-800">{metrics.profitFactor}</div>
            </div>

            <div className={`${glassCard} p-4 flex flex-col justify-center`}>
               <div className="text-[10px] text-slate-500 font-bold uppercase tracking-wider mb-1">Current Streak</div>
               <div className={`text-lg font-bold flex items-center gap-1 ${metrics.streakColor}`}>
                 <Activity size={14} /> {metrics.streakText}
               </div>
            </div>

            <div className={`${glassCard} p-4 flex flex-col justify-center`}>
               <div className="text-[10px] text-slate-500 font-bold uppercase tracking-wider mb-1">Max Win Streak</div>
               <div className="text-lg font-bold text-emerald-600 flex items-center gap-1">
                 {metrics.longestWinStreak}
               </div>
            </div>

            <div className={`${glassCard} p-4 flex flex-col justify-center`}>
               <div className="text-[10px] text-slate-500 font-bold uppercase tracking-wider mb-1">Max Loss Streak</div>
               <div className="text-lg font-bold text-rose-600 flex items-center gap-1">
                 {metrics.longestLossStreak}
               </div>
            </div>

            <div className={`${glassCard} p-5 col-span-2`}>
              <div className="flex justify-between items-end mb-3">
                <div className="text-xs text-slate-500 font-bold uppercase tracking-wider">
                  Daily DD Limit ({drawdownLimit}%)
                </div>
                <div className={`text-sm font-bold ${metrics.todayLoss > maxDailyLossAllowed ? 'text-rose-600' : 'text-slate-700'}`}>
                  -${metrics.todayLoss.toFixed(2)} / -${maxDailyLossAllowed.toFixed(2)}
                </div>
              </div>
              <div className="w-full bg-slate-200/50 backdrop-blur-sm rounded-full h-3 overflow-hidden border border-white/60">
                <div 
                  className={`h-full rounded-full transition-all duration-500 ${metrics.todayLoss > maxDailyLossAllowed ? 'bg-rose-500' : 'bg-slate-800'}`}
                  style={{ width: `${Math.min((metrics.todayLoss / maxDailyLossAllowed) * 100, 100)}%` }}
                ></div>
              </div>
            </div>
          </div>

          <CalendarWidget trades={trades} selectedDate={selectedDate} onSelectDate={setSelectedDate} />
        </div>

        {/* Right Column */}
        <div className="lg:col-span-8 space-y-8">
          
          <div className={`${glassCard} p-6`}>
            <h3 className="text-sm font-bold text-slate-800 uppercase tracking-wider mb-5 border-b border-white/40 pb-3">Equity Curve</h3>
            <div className="h-64 w-full">
              {chartData.length > 0 ? (
                <ResponsiveContainer width="100%" height="100%">
                  <LineChart data={chartData} margin={{ top: 5, right: 5, left: 10, bottom: 0 }}>
                    <CartesianGrid strokeDasharray="3 3" vertical={false} stroke="#cbd5e1" strokeOpacity={0.4} />
                    <XAxis dataKey="date" tick={{fontSize: 10, fill: '#64748b'}} axisLine={false} tickLine={false} />
                    <YAxis domain={['auto', 'auto']} tick={{fontSize: 10, fill: '#64748b'}} axisLine={false} tickLine={false} tickFormatter={(val) => `$${val}`} />
                    <Tooltip 
                      contentStyle={{borderRadius: '16px', border: '1px solid rgba(255,255,255,0.6)', backgroundColor: 'rgba(255,255,255,0.8)', backdropFilter: 'blur(12px)', boxShadow: '0 4px 6px -1px rgba(0, 0, 0, 0.1)'}}
                      labelStyle={{fontWeight: 'bold', color: '#334155', marginBottom: '4px', fontSize: '12px'}}
                      itemStyle={{fontSize: '12px', color: '#0f172a', fontWeight: '500'}}
                      formatter={(value) => [`$${parseFloat(value).toFixed(2)}`, 'Balance']}
                    />
                    <Line type="monotone" dataKey="balance" stroke="#0f172a" strokeWidth={3} dot={false} activeDot={{r: 6, fill: '#0f172a', stroke: '#fff', strokeWidth: 3}} />
                  </LineChart>
                </ResponsiveContainer>
              ) : (
                <div className="w-full h-full flex items-center justify-center text-sm text-slate-400 font-medium">
                  No data available for chart. Log executions to see equity curve.
                </div>
              )}
            </div>
          </div>

          {/* iOS Segmented Control Tabs */}
          <div className="flex bg-slate-200/50 backdrop-blur-md p-1.5 rounded-[1.25rem] w-full md:w-fit border border-white/40 shadow-inner">
            {['ledger', 'analysis', 'rules'].map(tab => (
              <button 
                key={tab}
                onClick={() => setActiveTab(tab)}
                className={`flex-1 md:px-8 py-2.5 font-bold text-xs tracking-wider uppercase rounded-xl transition-all duration-300 ${activeTab === tab ? 'bg-white shadow-md text-slate-900' : 'text-slate-500 hover:text-slate-800'}`}
              >
                {tab === 'ledger' ? 'Ledger' : tab === 'analysis' ? 'Analysis' : 'Rules'}
              </button>
            ))}
          </div>

          {/* Tab Content: Ledger */}
          {activeTab === 'ledger' && (
            <div className="space-y-8 animate-in fade-in slide-in-from-bottom-2 duration-300">
              <TradeForm setTrades={setTrades} />

              <div className={`${glassCard} overflow-hidden flex flex-col`}>
                <div className="px-5 py-4 border-b border-white/60 bg-white/40 flex justify-between items-center">
                  <h2 className="text-sm font-bold text-slate-800 uppercase tracking-wider">
                    Execution Ledger {selectedDate && <span className="text-emerald-600 ml-2">(Filtered: {selectedDate})</span>}
                  </h2>
                  {selectedDate && (
                    <button onClick={() => setSelectedDate(null)} className="text-xs bg-white/50 backdrop-blur-sm border border-white/60 hover:bg-white/80 text-slate-700 px-4 py-2 rounded-xl transition-all shadow-sm font-bold">
                      Clear Filter
                    </button>
                  )}
                </div>
                
                <div className="overflow-x-auto">
                  <table className="w-full text-sm text-left text-slate-700 whitespace-nowrap">
                    <thead className="text-[10px] text-slate-500 uppercase bg-white/30 border-b border-white/60 tracking-wider">
                      <tr>
                        <th className="px-5 py-4 font-bold">Date / Asset</th>
                        <th className="px-5 py-4 font-bold">Bias / Dir</th>
                        <th className="px-5 py-4 font-bold">Session / Setup</th>
                        <th className="px-5 py-4 font-bold">Psych / Exe</th>
                        <th className="px-5 py-4 font-bold">Analysis & Lessons</th>
                        <th className="px-5 py-4 font-bold text-right">R:R / PnL</th>
                        <th className="px-5 py-4 font-bold text-center">Charts</th>
                        <th className="px-5 py-4"></th>
                      </tr>
                    </thead>
                    <tbody className="divide-y divide-white/40">
                      {filteredTrades.length === 0 ? (
                        <tr>
                          <td colSpan="8" className="px-5 py-12 text-center text-slate-400 font-medium">
                            {selectedDate ? `No executions found for ${selectedDate}.` : 'No executions logged yet. Awaiting setups.'}
                          </td>
                        </tr>
                      ) : (
                        filteredTrades.map((trade) => (
                          <tr key={trade.id} className="hover:bg-white/40 transition-colors">
                            <td className="px-5 py-4">
                              <div className="font-bold text-slate-900">{trade.asset}</div>
                              <div className="text-xs text-slate-500 mt-1 font-medium">{trade.date}</div>
                            </td>
                            <td className="px-5 py-4">
                              <div className="text-xs text-slate-600 mb-1 font-medium">HTF: {trade.bias}</div>
                              <span className={`px-2.5 py-1 rounded-lg text-[10px] font-bold uppercase tracking-wider ${trade.direction === 'Long' ? 'bg-emerald-100/80 text-emerald-800' : 'bg-rose-100/80 text-rose-800'}`}>
                                {trade.direction}
                              </span>
                            </td>
                            <td className="px-5 py-4">
                              <div className="text-xs font-bold text-slate-800">{trade.session || '-'}</div>
                              <div className="text-xs text-slate-500 mt-1">{trade.setupType || trade.reason || '-'}</div>
                            </td>
                            <td className="px-5 py-4">
                              <div className="text-xs font-bold text-slate-800">{trade.emotion}</div>
                              <div className="text-xs text-slate-500 mt-1">{trade.execution}</div>
                            </td>
                            <td className="px-5 py-4 min-w-[250px] whitespace-normal">
                              <div className="text-xs text-slate-800 mb-1"><span className="font-bold">Setup:</span> {trade.reason || '-'}</div>
                              <div className="text-xs text-emerald-800 mb-1"><span className="font-bold">Lesson:</span> {trade.lesson || '-'}</div>
                              <div className="text-xs text-blue-800"><span className="font-bold">Future:</span> {trade.futureAction || '-'}</div>
                              {trade.highImpactNews && <div className="text-[10px] text-rose-600 font-bold mt-1">⚠️ High Impact News</div>}
                            </td>
                            <td className="px-5 py-4 text-right">
                              <div className="text-xs text-slate-500 mb-1 font-mono font-medium">1:{trade.rr || '-'}</div>
                              <div className={`font-bold font-mono text-sm ${parseFloat(trade.pnl) >= 0 ? 'text-emerald-600' : 'text-rose-600'}`}>
                                {parseFloat(trade.pnl) >= 0 ? '+' : ''}{trade.pnl}
                              </div>
                            </td>
                            <td className="px-5 py-4 text-center">
                              <div className="flex items-center justify-center gap-2">
                                {trade.htfChart || trade.chartUrl ? (
                                  <a href={trade.htfChart || trade.chartUrl} target="_blank" rel="noopener noreferrer" className="inline-flex items-center justify-center p-2 text-slate-500 hover:text-blue-600 hover:bg-white/60 rounded-xl transition-colors" title="View HTF Chart">
                                    <span className="text-[10px] font-bold mr-1">HTF</span><ExternalLink size={14} />
                                  </a>
                                ) : <span className="text-slate-300">-</span>}
                                {trade.ltfChart ? (
                                  <a href={trade.ltfChart} target="_blank" rel="noopener noreferrer" className="inline-flex items-center justify-center p-2 text-slate-500 hover:text-blue-600 hover:bg-white/60 rounded-xl transition-colors" title="View LTF Chart">
                                    <span className="text-[10px] font-bold mr-1">LTF</span><ExternalLink size={14} />
                                  </a>
                                ) : <span className="text-slate-300">-</span>}
                              </div>
                            </td>
                            <td className="px-5 py-4 text-right">
                              <button onClick={() => handleDeleteTrade(trade.id)} className="p-2 text-slate-400 hover:text-rose-500 hover:bg-white/60 rounded-xl transition-colors" title="Delete Trade">
                                <Trash2 size={18} />
                              </button>
                            </td>
                          </tr>
                        ))
                      )}
                    </tbody>
                  </table>
                </div>
              </div>
            </div>
          )}

          {/* Tab Content: Periodic Analysis */}
          {activeTab === 'analysis' && (
            <div className="space-y-6 animate-in fade-in slide-in-from-bottom-2 duration-300 mb-10">
              
              <div className={`${glassCard} p-6 flex flex-col md:flex-row items-center justify-between gap-6`}>
                <div className="flex items-start gap-4">
                  <div className="p-4 bg-white/60 backdrop-blur-md rounded-2xl shadow-sm border border-white/60 text-slate-900 mt-1 shrink-0">
                    <Bot size={28} />
                  </div>
                  <div>
                    <h3 className="text-lg font-bold text-slate-900 tracking-tight mb-2">AI Performance Analysis</h3>
                    <p className="text-sm text-slate-600 font-medium max-w-xl leading-relaxed">
                      Export your structured trading data and periodic reviews into a ready-to-use prompt. Upload this file to an AI model to analyze your psychological patterns and edge.
                    </p>
                  </div>
                </div>
                <div className="flex flex-col gap-3 shrink-0 w-full md:w-auto">
                  <button onClick={() => handleExportForAI('weekly')} className={glassButtonSecondary}><Download size={14} /> 7-Day Export</button>
                  <button onClick={() => handleExportForAI('monthly')} className={glassButtonSecondary}><Download size={14} /> 30-Day Export</button>
                  <button onClick={() => handleExportForAI('yearly')} className={glassButtonSecondary}><Download size={14} /> 365-Day Export</button>
                </div>
              </div>

              <div className="flex items-center gap-2 overflow-x-auto pb-2">
                {['All', 'Weekly', 'Monthly', 'Yearly'].map(filter => (
                  <button
                    key={filter}
                    onClick={() => setAnalysisFilter(filter)}
                    className={`px-5 py-2 rounded-2xl text-xs font-bold uppercase tracking-wider whitespace-nowrap transition-all duration-300 ${
                      analysisFilter === filter 
                        ? 'bg-slate-900 text-white shadow-md' 
                        : 'bg-white/50 backdrop-blur-md border border-white/60 text-slate-600 hover:bg-white/80'
                    }`}
                  >
                    {filter} {filter !== 'All' && 'Reviews'}
                  </button>
                ))}
              </div>

              <div className="space-y-4">
                {reviews.filter(r => analysisFilter === 'All' || r.type === analysisFilter).length === 0 ? (
                  <div className={`${glassCard} p-8 text-center text-slate-500 font-medium text-sm`}>
                    No {analysisFilter !== 'All' ? analysisFilter.toLowerCase() : ''} reviews found. Wait for the automated prompts or log more executions.
                  </div>
                ) : (
                  reviews
                    .filter(r => analysisFilter === 'All' || r.type === analysisFilter)
                    .sort((a, b) => new Date(b.date) - new Date(a.date))
                    .map((review) => (
                      <div key={review.id} className={`${glassCard} overflow-hidden flex flex-col group hover:bg-white/80 transition-all`}>
                        <div className="px-5 py-4 border-b border-white/60 bg-white/40 flex justify-between items-center">
                          <div className="flex items-center gap-3">
                            <span className={`px-3 py-1 rounded-lg text-[10px] font-bold uppercase tracking-wider ${
                              review.type === 'Weekly' ? 'bg-blue-100/80 text-blue-900' :
                              review.type === 'Monthly' ? 'bg-purple-100/80 text-purple-900' :
                              'bg-amber-100/80 text-amber-900'
                            }`}>
                              {review.type} Review
                            </span>
                            <span className="text-xs font-bold text-slate-500">{review.date}</span>
                          </div>
                          <button onClick={() => handleDeleteReview(review.id)} className="text-slate-400 hover:text-rose-500 transition-colors opacity-0 group-hover:opacity-100 p-2 bg-white/50 rounded-full">
                            <Trash2 size={16} />
                          </button>
                        </div>
                        <div className="p-6">
                          <p className="text-sm text-slate-800 leading-relaxed whitespace-pre-wrap font-medium">
                            {review.content}
                          </p>
                        </div>
                      </div>
                    ))
                )}
              </div>
            </div>
          )}

          {/* Tab Content: My Rules */}
          {activeTab === 'rules' && (
            <div className="space-y-6 animate-in fade-in slide-in-from-bottom-2 duration-300 mb-10">
              <div className={`${glassCard} p-6`}>
                <div className="flex items-center gap-3 mb-6 border-b border-white/40 pb-4">
                  <div className="p-2 bg-white/60 rounded-xl shadow-sm border border-white/60">
                    <ListChecks size={20} className="text-slate-900" />
                  </div>
                  <h3 className="text-lg font-bold text-slate-900 tracking-tight">My Trading Rules</h3>
                </div>
                
                <form onSubmit={handleAddRule} className="flex gap-3 mb-8">
                  <input type="text" value={newRuleText} onChange={(e) => setNewRuleText(e.target.value)} placeholder="Enter a new trading rule..." className={glassInput} />
                  <button type="submit" className={glassButtonPrimary}>
                    <Plus size={16} /> Add Rule
                  </button>
                </form>

                <div className="space-y-3">
                  {rules.length === 0 ? (
                    <div className="p-8 text-center text-slate-400 font-medium text-sm border-2 border-dashed border-white/60 rounded-3xl bg-white/30">
                      No rules defined yet. Start building your trading plan above.
                    </div>
                  ) : (
                    rules.map((rule, index) => (
                      <div key={rule.id} className="flex items-start gap-4 p-5 bg-white/40 backdrop-blur-md border border-white/60 rounded-2xl group hover:bg-white/60 transition-all shadow-sm">
                        <div className="flex-shrink-0 w-8 h-8 rounded-full bg-slate-900/10 text-slate-800 font-bold text-sm flex items-center justify-center border border-white/50 shadow-inner">
                          {index + 1}
                        </div>
                        <p className="flex-1 text-sm text-slate-800 leading-relaxed font-semibold mt-1">
                          {rule.text}
                        </p>
                        <button onClick={() => handleDeleteRule(rule.id)} className="text-slate-400 hover:text-rose-500 opacity-0 group-hover:opacity-100 transition-opacity p-2 bg-white/50 rounded-full mt-0.5">
                          <Trash2 size={16} />
                        </button>
                      </div>
                    ))
                  )}
                </div>
              </div>
            </div>
          )}

        </div>
      </main>
    </div>
  );
}

function TradeForm({ setTrades }) {
  const todayStr = new Date().toISOString().split('T')[0];
  const [formData, setFormData] = useState({
    date: todayStr, asset: 'EUR/USD', bias: 'Neutral', direction: 'Long', session: 'New York', setupType: '', entryPrice: '', exitPrice: '', rr: '', pnl: '', emotion: 'Calm', execution: 'Perfect', reason: '', lesson: '', futureAction: '', highImpactNews: false, htfChart: '', ltfChart: ''
  });

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({ ...prev, [name]: type === 'checkbox' ? checked : value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!formData.pnl) return;
    const newTrade = { ...formData, id: Date.now().toString(), pnl: parseFloat(formData.pnl) };
    setTrades(prev => [newTrade, ...prev]);
    setFormData(prev => ({ ...prev, entryPrice: '', exitPrice: '', rr: '', pnl: '', reason: '', lesson: '', futureAction: '', highImpactNews: false, htfChart: '', ltfChart: '' }));
  };

  return (
    <div className={`${glassCard} p-6`}>
      <h3 className="text-sm font-bold text-slate-800 uppercase tracking-wider mb-5 border-b border-white/40 pb-4">Log Execution</h3>
      <form onSubmit={handleSubmit} className="space-y-5">
        <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
          <div><label className={labelClass}>Date</label><input type="date" name="date" value={formData.date} onChange={handleChange} className={glassInput} required /></div>
          <div>
            <label className={labelClass}>Asset</label>
            <select name="asset" value={formData.asset} onChange={handleChange} className={glassInput} required>
              <optgroup label="Forex"><option value="EUR/USD">EUR/USD</option><option value="GBP/USD">GBP/USD</option><option value="USD/JPY">USD/JPY</option></optgroup>
              <optgroup label="Commodities"><option value="XAU/USD">XAU/USD (Gold)</option><option value="USOIL">USOIL (WTI)</option></optgroup>
              <optgroup label="Indices"><option value="US30">US30</option><option value="NAS100">NAS100</option></optgroup>
              <optgroup label="Crypto"><option value="BTC/USD">BTC/USD</option><option value="ETH/USD">ETH/USD</option></optgroup>
            </select>
          </div>
          <div>
            <label className={labelClass}>Session</label>
            <select name="session" value={formData.session} onChange={handleChange} className={glassInput}>
              <option value="Asian">Asian</option><option value="London">London</option><option value="New York">New York</option><option value="Sydney">Sydney</option><option value="Out of Session">Out of Session</option>
            </select>
          </div>
          <div>
            <label className={labelClass}>HTF Bias</label>
            <select name="bias" value={formData.bias} onChange={handleChange} className={glassInput}><option value="Bullish">Bullish</option><option value="Bearish">Bearish</option><option value="Neutral">Neutral</option></select>
          </div>
          <div>
            <label className={labelClass}>Direction</label>
            <select name="direction" value={formData.direction} onChange={handleChange} className={glassInput}><option value="Long">Long</option><option value="Short">Short</option></select>
          </div>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-4 bg-white/30 backdrop-blur-sm p-5 rounded-3xl border border-white/50 shadow-inner">
          <div><label className={labelClass}>Setup Type</label><input type="text" name="setupType" value={formData.setupType} onChange={handleChange} className={glassInput} placeholder="e.g., FVG, Sweep, Breakout" /></div>
          <div>
            <label className={labelClass}>Emotion</label>
            <select name="emotion" value={formData.emotion} onChange={handleChange} className={glassInput}>
              <option value="Calm">Calm (Following Plan)</option><option value="FOMO">FOMO</option><option value="Revenge">Revenge Trading</option><option value="Hesitant">Hesitant / Anxious</option><option value="Greedy">Greedy / Overleveraged</option>
            </select>
          </div>
          <div>
            <label className={labelClass}>Execution Quality</label>
            <select name="execution" value={formData.execution} onChange={handleChange} className={glassInput}>
              <option value="Perfect">Perfect Entry</option><option value="Early Entry">Early Entry</option><option value="Late Entry">Late Entry</option><option value="Mistake">Fat Finger / Mistake</option>
            </select>
          </div>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
          <div><label className={labelClass}>Entry Price</label><input type="number" step="any" name="entryPrice" value={formData.entryPrice} onChange={handleChange} className={glassInput} placeholder="0.00" /></div>
          <div><label className={labelClass}>Exit Price</label><input type="number" step="any" name="exitPrice" value={formData.exitPrice} onChange={handleChange} className={glassInput} placeholder="0.00" /></div>
          <div>
            <label className={labelClass}>Risk:Reward</label>
            <div className="relative">
              <span className="absolute inset-y-0 left-0 flex items-center pl-4 text-slate-500 font-mono font-bold text-sm">1:</span>
              <input type="number" step="any" name="rr" value={formData.rr} onChange={handleChange} className={`${glassInput} pl-9 font-mono font-bold`} placeholder="2.5" />
            </div>
          </div>
          <div><label className={labelClass}>Net PnL ($)</label><input type="number" step="any" name="pnl" value={formData.pnl} onChange={handleChange} className={`${glassInput} font-mono font-bold bg-white/70`} placeholder="-500.00" required /></div>
        </div>

        <div className="space-y-4">
          <div><label className={labelClass}>Trade Reasoning / Narrative</label><input type="text" name="reason" value={formData.reason} onChange={handleChange} className={glassInput} placeholder="Explain why you took this trade..." /></div>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div><label className={labelClass}>Lesson of the Day</label><input type="text" name="lesson" value={formData.lesson} onChange={handleChange} className={glassInput} placeholder="What did you learn?" /></div>
            <div><label className={labelClass}>What to do / Not to do next</label><input type="text" name="futureAction" value={formData.futureAction} onChange={handleChange} className={glassInput} placeholder="Actionable step for tomorrow" /></div>
          </div>
        </div>

        <div className="flex flex-col gap-5 pt-5 border-t border-white/40">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div><label className={labelClass}>HTF Chart URL</label><input type="url" name="htfChart" value={formData.htfChart} onChange={handleChange} className={glassInput} placeholder="TradingView HTF Link" /></div>
            <div><label className={labelClass}>LTF Chart URL</label><input type="url" name="ltfChart" value={formData.ltfChart} onChange={handleChange} className={glassInput} placeholder="TradingView Execution Link" /></div>
          </div>
          <div className="flex flex-col md:flex-row items-center justify-between mt-2">
            <div className="flex items-center gap-3 mb-4 md:mb-0 bg-white/50 px-4 py-3 rounded-2xl border border-white/60 shadow-sm">
              <input type="checkbox" id="news" name="highImpactNews" checked={formData.highImpactNews} onChange={handleChange} className="w-5 h-5 text-slate-900 bg-white border-white/60 rounded focus:ring-slate-900" />
              <label htmlFor="news" className="text-sm font-bold text-slate-800">Traded during High Impact News?</label>
            </div>
            <button type="submit" className={`${glassButtonPrimary} px-10 py-4 w-full md:w-auto text-sm tracking-widest uppercase`}>Log Execution</button>
          </div>
        </div>
      </form>
    </div>
  );
}

function CalendarWidget({ trades, selectedDate, onSelectDate }) {
  const [currentMonth, setCurrentMonth] = useState(new Date());
  const daysInMonth = new Date(currentMonth.getFullYear(), currentMonth.getMonth() + 1, 0).getDate();
  const firstDayOfMonth = new Date(currentMonth.getFullYear(), currentMonth.getMonth(), 1).getDay();
  const monthNames = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];
  const dayNames = ["Su", "Mo", "Tu", "We", "Th", "Fr", "Sa"];

  const dailyData = useMemo(() => {
    const data = {};
    trades.forEach(t => {
      if (!t.date) return;
      if (!data[t.date]) data[t.date] = { pnl: 0, count: 0 };
      data[t.date].pnl += parseFloat(t.pnl) || 0;
      data[t.date].count += 1;
    });
    return data;
  }, [trades]);

  const renderCells = () => {
    const cells = [];
    for (let i = 0; i < firstDayOfMonth; i++) cells.push(<div key={`blank-${i}`} className="p-1"></div>);
    for (let day = 1; day <= daysInMonth; day++) {
      const dateStr = `${currentMonth.getFullYear()}-${String(currentMonth.getMonth() + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
      const dayData = dailyData[dateStr];
      const isSelected = selectedDate === dateStr;
      
      let bgClass = 'bg-white/50 hover:bg-white/80 border-white/60 text-slate-700 shadow-sm';
      let pnlText = null;

      if (dayData) {
        if (dayData.pnl > 0) { bgClass = 'bg-emerald-400/20 hover:bg-emerald-400/40 border-emerald-400/30 text-emerald-900 shadow-sm'; pnlText = `+${Math.round(dayData.pnl)}`; } 
        else if (dayData.pnl < 0) { bgClass = 'bg-rose-400/20 hover:bg-rose-400/40 border-rose-400/30 text-rose-900 shadow-sm'; pnlText = `${Math.round(dayData.pnl)}`; } 
        else { bgClass = 'bg-slate-300/30 hover:bg-slate-300/50 border-slate-400/30 text-slate-900 shadow-sm'; pnlText = '0'; }
      }

      if (isSelected) { bgClass = 'bg-slate-900/90 text-white border-slate-800 shadow-md transform scale-105'; pnlText = pnlText || '-'; }

      cells.push(
        <div key={day} className="aspect-square p-0.5">
          <button onClick={() => onSelectDate(isSelected ? null : dateStr)} className={`w-full h-full rounded-2xl border backdrop-blur-sm flex flex-col items-center justify-center p-1 transition-all ${bgClass}`}>
            <span className={`text-[11px] font-bold ${isSelected ? 'text-white' : 'text-slate-600'} ${dayData && !isSelected ? 'opacity-80' : ''}`}>{day}</span>
            {dayData && <span className={`text-[9px] font-mono font-bold truncate w-full text-center mt-0.5 ${isSelected ? 'text-slate-300' : ''}`}>{pnlText}</span>}
          </button>
        </div>
      );
    }
    return cells;
  };

  return (
    <div className={`${glassCard} p-5`}>
      <div className="flex justify-between items-center mb-5 border-b border-white/40 pb-4">
        <h3 className="text-sm font-bold text-slate-800 uppercase tracking-wider flex items-center gap-2">
          <Calendar size={18} className="text-slate-600" /> Matrix
        </h3>
        <div className="flex items-center gap-2 bg-white/50 backdrop-blur-md rounded-2xl p-1 border border-white/60 shadow-sm">
          <button onClick={() => setCurrentMonth(new Date(currentMonth.getFullYear(), currentMonth.getMonth() - 1, 1))} className="text-slate-500 hover:text-slate-900 hover:bg-white/80 p-1.5 rounded-xl transition-colors font-bold text-xs">&lt;</button>
          <span className="text-[11px] text-slate-900 font-bold uppercase tracking-wider w-24 text-center">{monthNames[currentMonth.getMonth()]} {currentMonth.getFullYear()}</span>
          <button onClick={() => setCurrentMonth(new Date(currentMonth.getFullYear(), currentMonth.getMonth() + 1, 1))} className="text-slate-500 hover:text-slate-900 hover:bg-white/80 p-1.5 rounded-xl transition-colors font-bold text-xs">&gt;</button>
        </div>
      </div>
      <div className="grid grid-cols-7 gap-1 text-center mb-2">{dayNames.map(day => <div key={day} className="text-[10px] text-slate-400 font-bold uppercase tracking-wider">{day}</div>)}</div>
      <div className="grid grid-cols-7 gap-1">{renderCells()}</div>
    </div>
  );
}

function OnboardingScreen({ onComplete }) {
  const [size, setSize] = useState(100000);
  const [dd, setDd] = useState(1.0);

  return (
    <div className="min-h-screen relative flex items-center justify-center p-4 z-0 overflow-hidden">
      <div className="fixed inset-0 z-[-1] bg-slate-50/50">
        <div className="absolute top-[-10%] left-[-10%] w-[40rem] h-[40rem] bg-blue-400/30 rounded-full blur-3xl mix-blend-multiply"></div>
        <div className="absolute bottom-[-10%] right-[-10%] w-[40rem] h-[40rem] bg-purple-400/30 rounded-full blur-3xl mix-blend-multiply"></div>
      </div>

      <div className={`${glassCard} w-full max-w-lg overflow-hidden animate-in fade-in zoom-in-95 duration-500`}>
        <div className="bg-slate-900/10 backdrop-blur-md border-b border-white/40 p-10 text-center">
          <div className="w-20 h-20 bg-white/60 rounded-3xl mx-auto mb-6 flex items-center justify-center shadow-sm border border-white/60">
            <Target size={40} className="text-slate-800" />
          </div>
          <h1 className="text-4xl font-bold text-slate-900 tracking-tight mb-2">dm journal</h1>
          <p className="text-slate-600 text-xs font-bold uppercase tracking-widest">Initial System Setup</p>
        </div>
        
        <div className="p-10 space-y-8 bg-white/40">
          <p className="text-sm text-slate-700 text-center font-semibold leading-relaxed">
            Welcome to your offline execution terminal. Set your account rules below to initialize the glass dashboard.
          </p>

          <div className="space-y-6">
            <div>
              <label className="block mb-2 text-xs font-bold text-slate-700 uppercase tracking-wide ml-1">Starting Account Size</label>
              <select value={size} onChange={(e) => setSize(Number(e.target.value))} className={`${glassInput} text-lg font-bold p-4`}>
                <option value="5000">$5,000</option><option value="10000">$10,000</option><option value="25000">$25,000</option><option value="50000">$50,000</option><option value="100000">$100,000</option><option value="200000">$200,000</option>
              </select>
            </div>
            <div>
              <label className="block mb-2 text-xs font-bold text-slate-700 uppercase tracking-wide ml-1">Daily Drawdown Limit</label>
              <select value={dd} onChange={(e) => setDd(Number(e.target.value))} className={`${glassInput} text-lg font-bold p-4`}>
                <option value="0.5">0.5% Limit</option><option value="1">1.0% Limit</option><option value="1.5">1.5% Limit</option><option value="2">2.0% Limit</option>
              </select>
            </div>
          </div>

          <button onClick={() => onComplete(size, dd)} className={`${glassButtonPrimary} w-full py-5 text-sm uppercase tracking-widest mt-4`}>
            Initialize Terminal <TrendingUp size={18} />
          </button>
        </div>
      </div>
    </div>
  );
}
