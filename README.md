# Data-hasil-analisis
hasil analisis saham
import React, { useState, useEffect } from "react"; import { motion } from "framer-motion"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Input } from "@/components/ui/input"; import { Select } from "@/components/ui/select"; import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer, } from "recharts";

export default function StockDashboard() { const [data, setData] = useState([]); const [search, setSearch] = useState(""); const [sector, setSector] = useState(""); const [filtered, setFiltered] = useState([]);

useEffect(() => { try { const saved = localStorage.getItem("stockData"); if (saved) setData(JSON.parse(saved)); } catch (e) { console.error("Error loading data", e); } }, []);

useEffect(() => { localStorage.setItem("stockData", JSON.stringify(data)); }, [data]);

useEffect(() => { let temp = [...data]; if (search) { temp = temp.filter((d) => d.name.toLowerCase().includes(search.toLowerCase()) ); } if (sector) { temp = temp.filter((d) => d.sector === sector); } setFiltered(temp); }, [search, sector, data]);

return ( <div className="min-h-screen bg-gradient-to-br from-gray-900 via-gray-800 to-black text-white p-6"> <h1 className="text-3xl font-bold mb-6 text-center"> 📊 Stock Analysis Dashboard </h1>

<div className="flex flex-wrap gap-4 justify-center mb-6">
    <Input
      placeholder="Search stock..."
      value={search}
      onChange={(e) => setSearch(e.target.value)}
      className="w-64"
    />
    <Select value={sector} onValueChange={setSector}>
      <option value="">All Sectors</option>
      <option value="Tech">Tech</option>
      <option value="Finance">Finance</option>
      <option value="Energy">Energy</option>
    </Select>
    <Button onClick={() => setData([])} variant="destructive">
      Clear Data
    </Button>
  </div>

  <div className="grid gap-6 md:grid-cols-2 xl:grid-cols-3">
    {filtered.map((stock, i) => (
      <motion.div
        key={i}
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.4, delay: i * 0.05 }}
      >
        <Card className="bg-white/10 backdrop-blur-md border border-white/20 shadow-xl">
          <CardContent className="p-4">
            <h2 className="text-xl font-semibold mb-2">{stock.name}</h2>
            <p className="text-sm opacity-80 mb-2">Sector: {stock.sector}</p>
            <div className="h-40">
              <ResponsiveContainer width="100%" height="100%">
                <LineChart data={stock.prices}>
                  <XAxis dataKey="date" hide={true} />
                  <YAxis hide={true} />
                  <Tooltip />
                  <Line type="monotone" dataKey="price" stroke="#00f2fe" />
                </LineChart>
              </ResponsiveContainer>
            </div>
          </CardContent>
        </Card>
      </motion.div>
    ))}
  </div>
</div>

); }

