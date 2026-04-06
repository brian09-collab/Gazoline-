import { useState, useRef, useCallback } from "react";

const cars = [
  { brand: "Audi", model: "A3 (8Y)", tank: 50 },
  { brand: "Audi", model: "A4 (B9)", tank: 65 },
  { brand: "BMW", model: "Série 1 (F40)", tank: 40 },
  { brand: "BMW", model: "Série 3 (G20)", tank: 59 },
  { brand: "Citroën", model: "C3 III", tank: 45 },
  { brand: "Citroën", model: "C4 III", tank: 50 },
  { brand: "Dacia", model: "Duster II", tank: 50 },
  { brand: "Dacia", model: "Sandero III", tank: 50 },
  { brand: "Ford", model: "Fiesta VIII", tank: 42 },
  { brand: "Ford", model: "Focus IV", tank: 52 },
  { brand: "Mercedes", model: "Classe A (W177)", tank: 51 },
  { brand: "Mercedes", model: "Classe C (W206)", tank: 66 },
  { brand: "Peugeot", model: "208 II", tank: 44 },
  { brand: "Peugeot", model: "2008 II", tank: 45 },
  { brand: "Peugeot", model: "308 III", tank: 54 },
  { brand: "Peugeot", model: "508 II (2019)", tank: 62 },
  { brand: "Peugeot", model: "Partner III", tank: 50 },
  { brand: "Renault", model: "Captur II", tank: 48 },
  { brand: "Renault", model: "Clio 5", tank: 40 },
  { brand: "Renault", model: "Kangoo III", tank: 50 },
  { brand: "Renault", model: "Megane IV", tank: 47 },
  { brand: "Renault", model: "Zoé", tank: null },
  { brand: "Tesla", model: "Model 3", tank: null },
  { brand: "Toyota", model: "Corolla XII", tank: 50 },
  { brand: "Toyota", model: "Yaris Cross", tank: 36 },
  { brand: "Toyota", model: "Yaris IV", tank: 36 },
  { brand: "Volkswagen", model: "Golf VIII", tank: 50 },
  { brand: "Volkswagen", model: "Passat VIII", tank: 70 },
  { brand: "Volkswagen", model: "Polo VI", tank: 40 },
];

const brands = [...new Set(cars.map(c => c.brand))].sort();

// Vertical gauge: 0 at bottom (empty), 1 at top (full) — like Peugeot 508
function VerticalGauge({ pct, onChange }) {
  const trackRef = useRef(null);
  const dragging = useRef(false);

  const TRACK_TOP = 20;
  const TRACK_BOT = 180;
  const TRACK_H = TRACK_BOT - TRACK_TOP;
  const CX = 50;

  // pct 0 = bottom, 100 = top
  const needleY = TRACK_BOT - (pct / 100) * TRACK_H;
  const fillH = (pct / 100) * TRACK_H;

  const color = pct < 15 ? "#ff3b3b" : pct < 40 ? "#ffb347" : "#4dffb4";

  const getPctFromEvent = useCallback((e, el) => {
    const rect = el.getBoundingClientRect();
    const clientY = e.touches ? e.touches[0].clientY : e.clientY;
    // Map clientY to SVG coords (SVG height = 200)
    const svgY = (clientY - rect.top) * (200 / rect.height);
    const raw = (TRACK_BOT - svgY) / TRACK_H;
    return Math.round(Math.max(0, Math.min(1, raw)) * 100);
  }, []);

  const onMove = useCallback((e) => {
    if (!dragging.current || !trackRef.current) return;
    e.preventDefault();
    onChange(getPctFromEvent(e, trackRef.current));
  }, [getPctFromEvent, onChange]);

  const onDown = useCallback((e) => {
    dragging.current = true;
    onMove(e);
  }, [onMove]);

  const onUp = useCallback(() => { dragging.current = false; }, []);

  return (
    <div style={{ display: "flex", flexDirection: "column", alignItems: "center", gap: "8px" }}>
      <svg
        ref={trackRef}
        width="100" height="200"
        viewBox="0 0 100 200"
        style={{ cursor: "ns-resize", touchAction: "none", userSelect: "none" }}
        onMouseDown={onDown} onMouseMove={onMove} onMouseUp={onUp} onMouseLeave={onUp}
        onTouchStart={onDown} onTouchMove={onMove} onTouchEnd={onUp}
      >
        {/* Track background */}
        <rect x={CX - 6} y={TRACK_TOP} width={12} height={TRACK_H}
          rx="6" fill="rgba(255,255,255,0.07)" />

        {/* Filled part (from bottom up) */}
        {fillH > 0 && (
          <rect
            x={CX - 6} y={needleY} width={12} height={fillH}
            rx="6" fill={color}
            style={{ filter: `drop-shadow(0 0 5px ${color})`, transition: "fill 0.3s" }}
          />
        )}

        {/* Tick marks + labels */}
        {[
          { p: 100, label: "1" },
          { p: 50,  label: "1/2" },
          { p: 0,   label: "0" },
        ].map(({ p, label }) => {
          const y = TRACK_BOT - (p / 100) * TRACK_H;
          return (
            <g key={p}>
              <line x1={CX + 10} y1={y} x2={CX + 16} y2={y}
                stroke="rgba(255,255,255,0.35)" strokeWidth="1.5" />
              <text x={CX + 22} y={y + 4} fill="rgba(255,255,255,0.5)"
                fontSize="11" fontFamily="'Barlow Condensed',sans-serif" fontWeight="700">
                {label}
              </text>
            </g>
          );
        })}

        {/* Quarter ticks */}
        {[25, 75].map(p => {
          const y = TRACK_BOT - (p / 100) * TRACK_H;
          return (
            <line key={p} x1={CX + 10} y1={y} x2={CX + 13} y2={y}
              stroke="rgba(255,255,255,0.2)" strokeWidth="1" />
          );
        })}

        {/* Needle (horizontal line = aiguille) */}
        <line x1={CX - 18} y1={needleY} x2={CX + 8} y2={needleY}
          stroke="white" strokeWidth="2.5" strokeLinecap="round"
          style={{ filter: "drop-shadow(0 0 4px rgba(255,255,255,0.8))", transition: "none" }} />

        {/* Needle tip triangle */}
        <polygon
          points={`${CX - 20},${needleY} ${CX - 13},${needleY - 5} ${CX - 13},${needleY + 5}`}
          fill="white"
          style={{ filter: "drop-shadow(0 0 3px rgba(255,255,255,0.8))" }}
        />

        {/* Fuel icon at bottom */}
        <text x={CX - 18} y={TRACK_BOT + 16} fill="rgba(255,100,100,0.7)"
          fontSize="14" fontFamily="sans-serif" textAnchor="middle">⛽</text>
      </svg>
      <div style={{ color: "rgba(255,255,255,0.3)", fontSize: "11px", fontFamily: "'Barlow Condensed',sans-serif", letterSpacing: "1px" }}>
        glisse l'aiguille ↕
      </div>
    </div>
  );
}

function HistoryItem({ entry, onDelete, idx }) {
  return (
    <div style={{
      display: "flex", alignItems: "center", justifyContent: "space-between",
      background: "rgba(255,255,255,0.03)", borderRadius: "14px", padding: "14px 16px",
      borderLeft: `3px solid ${entry.color}`, animation: "fadeIn 0.3s ease",
    }}>
      <div style={{ flex: 1, minWidth: 0 }}>
        <div style={{ display: "flex", alignItems: "center", gap: "7px", flexWrap: "wrap" }}>
          <span style={{ color: "white", fontSize: "14px", fontWeight: 700, fontFamily: "'Barlow Condensed',sans-serif" }}>{entry.brand}</span>
          <span style={{ color: "rgba(255,255,255,0.45)", fontSize: "13px", fontFamily: "'Barlow Condensed',sans-serif" }}>{entry.model}</span>
        </div>
        <div style={{ color: "rgba(255,255,255,0.25)", fontSize: "11px", marginTop: "3px" }}>{entry.date}</div>
      </div>
      <div style={{ display: "flex", alignItems: "center", gap: "12px", flexShrink: 0 }}>
        <div style={{ textAlign: "right" }}>
          <div style={{ color: entry.color, fontSize: "17px", fontWeight: 800, fontFamily: "'Barlow Condensed',sans-serif" }}>{entry.total.toFixed(2)} €</div>
          <div style={{ color: "rgba(255,255,255,0.3)", fontSize: "11px" }}>{entry.liters}L · {entry.pricePerL.toFixed(3)}€/L</div>
        </div>
        <button onClick={() => onDelete(idx)} style={{
          background: "rgba(255,70,70,0.12)", border: "none", borderRadius: "8px",
          color: "#ff5555", cursor: "pointer", padding: "7px 9px", fontSize: "12px",
        }}>✕</button>
      </div>
    </div>
  );
}

export default function FuelTracker() {
  const [selectedBrand, setSelectedBrand] = useState("");
  const [selectedCar, setSelectedCar]     = useState(null);
  const [currentFuelPct, setCurrentFuelPct] = useState(10);
  const [litersInput, setLitersInput]     = useState("");
  const [pricePerLiter, setPricePerLiter] = useState(1.99);
  const [priceInput, setPriceInput] = useState("1.99");
  const [history, setHistory]             = useState([]);

  const filteredCars = cars.filter(c => c.brand === selectedBrand);

  const litersAlready = selectedCar?.tank ? selectedCar.tank * currentFuelPct / 100 : 0;
  const litersToFill  = selectedCar?.tank ? Math.max(0, selectedCar.tank - litersAlready) : 0;
  const liters = litersInput !== "" ? parseFloat(litersInput) || 0 : litersToFill;
  const total  = (liters * pricePerLiter).toFixed(2);
  const fuelColor = currentFuelPct < 15 ? "#ff3b3b" : currentFuelPct < 40 ? "#ffb347" : "#4dffb4";
  const canAdd = liters > 0 && selectedCar;

  const handleAdd = () => {
    if (!canAdd) return;
    setHistory(h => [{
      brand: selectedCar.brand, model: selectedCar.model,
      liters: parseFloat(liters.toFixed(1)), pricePerL: pricePerLiter,
      total: parseFloat(total), color: fuelColor,
      date: new Date().toLocaleDateString("fr-FR", { day: "2-digit", month: "short", year: "numeric", hour: "2-digit", minute: "2-digit" }),
    }, ...h]);
  };

  const handleDelete = idx => setHistory(h => h.filter((_, i) => i !== idx));
  const totalSpent  = history.reduce((s, e) => s + e.total, 0);
  const totalLiters = history.reduce((s, e) => s + e.liters, 0);

  const lbl = { color: "rgba(255,255,255,0.4)", fontSize: "10px", letterSpacing: "2.5px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700 };

  return (
    <div style={{
      minHeight: "100vh", background: "#0b0c0f", fontFamily: "'Barlow',sans-serif",
      display: "flex", flexDirection: "column", alignItems: "center",
      padding: "28px 16px 48px",
      backgroundImage: "radial-gradient(ellipse 70% 35% at 50% 0%, rgba(255,140,20,0.09) 0%, transparent 70%)",
    }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800&family=Barlow:wght@400;500;600&display=swap');
        * { box-sizing: border-box; }
        input[type=range] { -webkit-appearance:none; width:100%; height:5px; border-radius:3px; background:rgba(255,255,255,0.1); outline:none; cursor:pointer; }
        input[type=range]::-webkit-slider-thumb { -webkit-appearance:none; width:20px; height:20px; border-radius:50%; background:#ff9a1e; cursor:pointer; box-shadow:0 0 12px rgba(255,154,30,0.6); }
        input[type=number]::-webkit-inner-spin-button,input[type=number]::-webkit-outer-spin-button { -webkit-appearance:none; }
        select { -webkit-appearance:none; }
        @keyframes fadeIn { from{opacity:0;transform:translateY(-6px)} to{opacity:1;transform:translateY(0)} }
      `}</style>

      <div style={{ textAlign: "center", marginBottom: "30px" }}>
        <div style={{ fontSize: "10px", letterSpacing: "5px", color: "#ff9a1e", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, marginBottom: "8px" }}>TRAQUEUR CARBURANT</div>
        <h1 style={{ color: "white", fontSize: "38px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, margin: 0, letterSpacing: "2px" }}>⛽ PAR VOITURE</h1>
      </div>

      <div style={{ background: "rgba(255,255,255,0.04)", borderRadius: "22px", border: "1px solid rgba(255,255,255,0.07)", padding: "26px", width: "100%", maxWidth: "420px", marginBottom: "16px" }}>

        {/* Brand */}
        <div style={{ marginBottom: "12px" }}>
          <label style={lbl}>MARQUE</label>
          <select value={selectedBrand} onChange={e => { setSelectedBrand(e.target.value); setSelectedCar(null); setCurrentFuelPct(10); setLitersInput(""); }} style={{
            width: "100%", marginTop: "7px", padding: "13px 14px", borderRadius: "13px",
            background: "rgba(255,255,255,0.06)", border: "1px solid rgba(255,255,255,0.09)",
            color: selectedBrand ? "white" : "rgba(255,255,255,0.3)",
            fontSize: "15px", fontFamily: "'Barlow',sans-serif", cursor: "pointer", outline: "none",
          }}>
            <option value="" style={{ background: "#18191d" }}>Choisir une marque…</option>
            {brands.map(b => <option key={b} value={b} style={{ background: "#18191d" }}>{b}</option>)}
          </select>
        </div>

        {/* Model */}
        {selectedBrand && (
          <div style={{ marginBottom: "20px", animation: "fadeIn 0.25s ease" }}>
            <label style={lbl}>MODÈLE</label>
            <select value={selectedCar?.model || ""} onChange={e => { setSelectedCar(filteredCars.find(c => c.model === e.target.value) || null); setCurrentFuelPct(10); setLitersInput(""); }} style={{
              width: "100%", marginTop: "7px", padding: "13px 14px", borderRadius: "13px",
              background: "rgba(255,255,255,0.06)", border: "1px solid rgba(255,255,255,0.09)",
              color: selectedCar ? "white" : "rgba(255,255,255,0.3)",
              fontSize: "15px", fontFamily: "'Barlow',sans-serif", cursor: "pointer", outline: "none",
            }}>
              <option value="" style={{ background: "#18191d" }}>Choisir un modèle…</option>
              {filteredCars.map(c => (
                <option key={c.model} value={c.model} style={{ background: "#18191d" }}>
                  {c.model}{c.tank ? ` — ${c.tank}L` : ""}
                </option>
              ))}
            </select>
          </div>
        )}

        {selectedCar && !selectedCar.tank && (
          <div style={{ background: "rgba(77,255,180,0.07)", borderRadius: "13px", padding: "14px", textAlign: "center", color: "#4dffb4", fontSize: "14px", border: "1px solid rgba(77,255,180,0.15)" }}>
            ⚡ Véhicule électrique — pas de carburant à calculer !
          </div>
        )}

        {selectedCar?.tank && (
          <div style={{ animation: "fadeIn 0.25s ease" }}>
            <label style={lbl}>OÙ EST TON AIGUILLE ?</label>
            <div style={{ color: "rgba(255,255,255,0.25)", fontSize: "11px", marginTop: "4px", marginBottom: "16px" }}>
              Glisse l'aiguille au même niveau que sur ton tableau de bord
            </div>

            {/* Gauge + info side by side */}
            <div style={{ display: "flex", alignItems: "center", gap: "20px", marginBottom: "20px" }}>
              <VerticalGauge pct={currentFuelPct} onChange={p => { setCurrentFuelPct(p); setLitersInput(""); }} />

              <div style={{ flex: 1, display: "flex", flexDirection: "column", gap: "12px" }}>
                <div style={{ background: "rgba(255,255,255,0.04)", borderRadius: "14px", padding: "16px", border: "1px solid rgba(255,255,255,0.07)" }}>
                  <div style={{ color: "rgba(255,255,255,0.3)", fontSize: "10px", letterSpacing: "2px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, marginBottom: "6px" }}>RESTANT</div>
                  <div style={{ color: fuelColor, fontSize: "28px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800 }}>
                    {litersAlready.toFixed(1)}<span style={{ fontSize: "16px" }}>L</span>
                  </div>
                  <div style={{ color: "rgba(255,255,255,0.2)", fontSize: "12px", marginTop: "2px" }}>{currentFuelPct}% du réservoir</div>
                </div>

                <div style={{ background: "rgba(255,154,30,0.08)", borderRadius: "14px", padding: "16px", border: "1px solid rgba(255,154,30,0.2)" }}>
                  <div style={{ color: "rgba(255,255,255,0.3)", fontSize: "10px", letterSpacing: "2px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, marginBottom: "6px" }}>À RAJOUTER</div>
                  <div style={{ color: "#ff9a1e", fontSize: "28px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800 }}>
                    {litersToFill.toFixed(1)}<span style={{ fontSize: "16px" }}>L</span>
                  </div>
                  <div style={{ color: "rgba(255,255,255,0.2)", fontSize: "12px", marginTop: "2px" }}>pour faire le plein</div>
                </div>
              </div>
            </div>

            {/* Manual override */}
            <div style={{ marginBottom: "20px" }}>
              <label style={lbl}>AJUSTER LES LITRES (OPTIONNEL)</label>
              <div style={{ display: "flex", alignItems: "center", marginTop: "8px", background: "rgba(255,255,255,0.06)", borderRadius: "13px", border: "1px solid rgba(255,154,30,0.25)", overflow: "hidden" }}>
                <input type="number" min="0" max={selectedCar.tank} step="0.5"
                  value={litersInput}
                  placeholder={litersToFill.toFixed(1)}
                  onChange={e => setLitersInput(e.target.value)}
                  style={{ flex: 1, padding: "13px 15px", background: "transparent", border: "none", color: "white", fontSize: "24px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, outline: "none" }} />
                <span style={{ padding: "0 16px", color: "#ff9a1e", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, fontSize: "17px" }}>L</span>
              </div>
            </div>

            {/* Price */}
            <div style={{ marginBottom: "20px" }}>
              <label style={lbl}>PRIX AU LITRE</label>
              <div style={{ display: "flex", alignItems: "center", marginTop: "8px", background: "rgba(255,255,255,0.06)", borderRadius: "13px", border: "1px solid rgba(255,154,30,0.25)", overflow: "hidden" }}>
                <input
                  type="number" min="0" max="9" step="0.001"
                  value={priceInput}
                  onChange={e => {
                    setPriceInput(e.target.value);
                    const v = parseFloat(e.target.value);
                    if (!isNaN(v) && v > 0) setPricePerLiter(v);
                  }}
                  onFocus={e => e.target.select()}
                  placeholder="0.000"
                  style={{ flex: 1, padding: "13px 15px", background: "transparent", border: "none", color: "white", fontSize: "24px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, outline: "none" }}
                />
                <span style={{ padding: "0 16px", color: "#ff9a1e", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, fontSize: "17px" }}>€/L</span>
              </div>
              <div style={{ marginTop: "10px" }}>
                <div style={{ display: "flex", justifyContent: "space-between", marginBottom: "6px" }}>
                  <span style={{ color: "rgba(255,255,255,0.22)", fontSize: "11px" }}>ou glisse</span>
                  <span style={{ color: "#ff9a1e", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, fontSize: "13px" }}>{pricePerLiter.toFixed(3)} €</span>
                </div>
                <input type="range" min="1.00" max="2.50" step="0.001"
                  value={Math.min(Math.max(pricePerLiter, 1.00), 2.50)}
                  onChange={e => {
                    const v = parseFloat(e.target.value);
                    setPricePerLiter(v);
                    setPriceInput(v.toFixed(3));
                  }} />
                <div style={{ display: "flex", justifyContent: "space-between", marginTop: "4px" }}>
                  <span style={{ color: "rgba(255,255,255,0.15)", fontSize: "10px" }}>1.00€</span>
                  <span style={{ color: "rgba(255,255,255,0.15)", fontSize: "10px" }}>2.50€</span>
                </div>
              </div>
            </div>

            {/* Total */}
            <div style={{
              background: "linear-gradient(135deg, rgba(255,154,30,0.13), rgba(255,90,20,0.07))",
              borderRadius: "16px", padding: "22px", textAlign: "center",
              border: "1px solid rgba(255,154,30,0.18)", marginBottom: "16px",
            }}>
              <div style={{ color: "rgba(255,255,255,0.3)", fontSize: "10px", letterSpacing: "3px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, marginBottom: "8px" }}>TOTAL À PAYER</div>
              <div style={{ color: "#ff9a1e", fontSize: "56px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, lineHeight: 1 }}>
                {canAdd ? `${total} €` : "—"}
              </div>
            </div>

            <button onClick={handleAdd} disabled={!canAdd} style={{
              width: "100%", padding: "15px", borderRadius: "13px",
              background: canAdd ? "#ff9a1e" : "rgba(255,255,255,0.04)",
              border: "none", color: canAdd ? "#0b0c0f" : "rgba(255,255,255,0.15)",
              fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800, fontSize: "15px",
              letterSpacing: "1.5px", cursor: canAdd ? "pointer" : "not-allowed", transition: "all 0.2s ease",
            }}>
              + SAUVEGARDER DANS L'HISTORIQUE
            </button>
          </div>
        )}
      </div>

      {history.length > 0 && (
        <div style={{ width: "100%", maxWidth: "420px", animation: "fadeIn 0.3s ease" }}>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: "12px", marginBottom: "20px" }}>
            {[
              { label: "TOTAL DÉPENSÉ", value: `${totalSpent.toFixed(2)} €`, color: "#ff9a1e" },
              { label: "TOTAL LITRES",  value: `${totalLiters.toFixed(1)} L`, color: "#4dffb4" },
            ].map(s => (
              <div key={s.label} style={{ background: "rgba(255,255,255,0.03)", borderRadius: "14px", padding: "18px", textAlign: "center", border: "1px solid rgba(255,255,255,0.06)" }}>
                <div style={{ color: "rgba(255,255,255,0.3)", fontSize: "10px", letterSpacing: "2px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, marginBottom: "6px" }}>{s.label}</div>
                <div style={{ color: s.color, fontSize: "24px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 800 }}>{s.value}</div>
              </div>
            ))}
          </div>
          <div style={{ color: "rgba(255,255,255,0.22)", fontSize: "10px", letterSpacing: "2.5px", fontFamily: "'Barlow Condensed',sans-serif", fontWeight: 700, marginBottom: "10px" }}>
            HISTORIQUE — {history.length} ENTRÉE{history.length > 1 ? "S" : ""}
          </div>
          <div style={{ display: "flex", flexDirection: "column", gap: "8px" }}>
            {history.map((e, i) => <HistoryItem key={i} entry={e} onDelete={handleDelete} idx={i} />)}
          </div>
        </div>
      )}
    </div>
  );
}
