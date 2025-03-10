`import { PriceChart } from "@/components/price-chart"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { ArrowLeft } from "lucide-react"
import Link from "next/link"

async function getCoinData(id: string) {
  // In a real app, this would fetch data from an API
  // For demo purposes, we'll return mock data
  return {
    id,
    name: "Bitcoin",
    symbol: "BTC",
    image: "https://assets.coingecko.com/coins/images/1/large/bitcoin.png",
    current_price: 50000,
    market_cap: 950000000000,
    market_cap_rank: 1,
    price_change_percentage_24h: 2.5,
    description: {
      en: "Bitcoin is the first successful internet money based on peer-to-peer technology; whereby no central bank or authority is involved in the transaction and production of the Bitcoin currency. It was created by an anonymous individual/group under the name, Satoshi Nakamoto. The source code is available publicly as an open source project, anybody can look at it and be part of the developmental process.",
    },
    links: {
      homepage: ["https://bitcoin.org/"],
      blockchain_site: ["https://blockchair.com/bitcoin/", "https://btc.com/", "https://btc.tokenview.io/"],
    },
  }
}

export default async function CoinPage({ params }: { params: { id: string } }) {
  const coin = await getCoinData(params.id)

  return (
    <main className="container mx-auto px-4 py-8">
      <Link
        href="/"
        className="flex items-center gap-1 text-muted-foreground mb-6 hover:text-foreground transition-colors"
      >
        <ArrowLeft className="h-4 w-4" />
        Back to all coins
      </Link>

      <div className="flex flex-col md:flex-row items-start md:items-center gap-4 mb-8">
        <img src={coin.image || "/placeholder.svg"} alt={coin.name} className="w-16 h-16" />
        <div>
          <h1 className="text-3xl font-bold">{coin.name}</h1>
          <div className="flex items-center gap-2">
            <span className="text-muted-foreground uppercase">{coin.symbol}</span>
            <span className="text-sm bg-muted px-2 py-0.5 rounded">Rank #{coin.market_cap_rank}</span>
          </div>
        </div>
        <div className="md:ml-auto">
          <div className="text-3xl font-bold">${coin.current_price.toLocaleString()}</div>
          <div className={`text-sm ${coin.price_change_percentage_24h > 0 ? "text-green-600" : "text-red-600"}`}>
            {coin.price_change_percentage_24h > 0 ? "+" : ""}
            {coin.price_change_percentage_24h.toFixed(2)}% (24h)
          </div>
        </div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div className="lg:col-span-2">
          <PriceChart coinId={params.id} />
        </div>
        <div>
          <Card>
            <CardHeader>
              <CardTitle>Market Stats</CardTitle>
            </CardHeader>
            <CardContent>
              <dl className="space-y-4">
                <div className="flex justify-between">
                  <dt className="text-muted-foreground">Market Cap</dt>
                  <dd className="font-medium">${coin.market_cap.toLocaleString()}</dd>
                </div>
                <div className="flex justify-between">
                  <dt className="text-muted-foreground">Market Cap Rank</dt>
                  <dd className="font-medium">#{coin.market_cap_rank}</dd>
                </div>
              </dl>
            </CardContent>
          </Card>

          <Card className="mt-6">
            <CardHeader>
              <CardTitle>Info</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="space-y-4">
                <div>
                  <h3 className="font-medium mb-2">Website</h3>
                  <div className="flex flex-wrap gap-2">
                    {coin.links.homepage.map((link, i) =>
                      link ? (
                        <a
                          key={i}
                          href={link}
                          target="_blank"
                          rel="noopener noreferrer"
                          className="text-sm bg-primary/10 text-primary px-3 py-1 rounded-full hover:bg-primary/20 transition-colors"
                        >
                          {new URL(link).hostname}
                        </a>
                      ) : null,
                    )}
                  </div>
                </div>

                <div>
                  <h3 className="font-medium mb-2">Explorers</h3>
                  <div className="flex flex-wrap gap-2">
                    {coin.links.blockchain_site.slice(0, 3).map((link, i) =>
                      link ? (
                        <a
                          key={i}
                          href={link}
                          target="_blank"
                          rel="noopener noreferrer"
                          className="text-sm bg-primary/10 text-primary px-3 py-1 rounded-full hover:bg-primary/20 transition-colors"
                        >
                          {new URL(link).hostname}
                        </a>
                      ) : null,
                    )}
                  </div>
                </div>
              </div>
            </CardContent>
          </Card>
        </div>
      </div>

      <Card className="mt-8">
        <CardHeader>
          <CardTitle>About {coin.name}</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="prose max-w-none" dangerouslySetInnerHTML={{ __html: coin.description.en }} />
        </CardContent>
      </Card>
    </main>
  )
}

`export default function Loading() {
  return null
}

import { CryptoTable } from "@/components/crypto-table"
import { SearchBar } from "@/components/search-bar"
import { TrendingCoins } from "@/components/trending-coins"

export default function Home() {
  return (
    <main className="container mx-auto px-4 py-8">
      <h1 className="text-4xl font-bold mb-2">Cryptocurrency Tracker</h1>
      <p className="text-muted-foreground mb-8">Track prices and market data for top cryptocurrencies</p>

      <SearchBar />

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 mt-8">
        <div className="lg:col-span-2">
          <CryptoTable />
        </div>
        <div>
          <TrendingCoins />
        </div>
      </div>
    </main>
  )
}

"use client"

import { useState, useEffect } from "react"
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { ArrowDown, ArrowUp, Loader2 } from "lucide-react"

interface Cryptocurrency {
  id: string
  symbol: string
  name: string
  image: string
  current_price: number
  market_cap: number
  market_cap_rank: number
  price_change_percentage_24h: number
  total_volume: number
}

export function CryptoTable() {
  const [cryptocurrencies, setCryptocurrencies] = useState<Cryptocurrency[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    const fetchCryptocurrencies = async () => {
      try {
        setLoading(true)
        const response = await fetch(
          "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=20&page=1&sparkline=false&price_change_percentage=24h",
        )

        if (!response.ok) {
          throw new Error("Failed to fetch cryptocurrency data")
        }

        const data = await response.json()
        setCryptocurrencies(data)
      } catch (err) {
        setError(err instanceof Error ? err.message : "An unknown error occurred")
      } finally {
        setLoading(false)
      }
    }

    fetchCryptocurrencies()
  }, [])

  const formatCurrency = (value: number) => {
    return new Intl.NumberFormat("en-US", {
      style: "currency",
      currency: "USD",
      minimumFractionDigits: value < 1 ? 4 : 2,
      maximumFractionDigits: value < 1 ? 6 : 2,
    }).format(value)
  }

  const formatMarketCap = (value: number) => {
    if (value >= 1e12) {
      return `$${(value / 1e12).toFixed(2)}T`
    } else if (value >= 1e9) {
      return `$${(value / 1e9).toFixed(2)}B`
    } else if (value >= 1e6) {
      return `$${(value / 1e6).toFixed(2)}M`
    } else {
      return formatCurrency(value)
    }
  }

  if (loading) {
    return (
      <Card>
        <CardHeader>
          <CardTitle>Top Cryptocurrencies</CardTitle>
        </CardHeader>
        <CardContent className="flex justify-center items-center h-64">
          <Loader2 className="h-8 w-8 animate-spin text-muted-foreground" />
        </CardContent>
      </Card>
    )
  }

  if (error) {
    return (
      <Card>
        <CardHeader>
          <CardTitle>Top Cryptocurrencies</CardTitle>
        </CardHeader>
        <CardContent>
          <div className="text-center text-destructive">
            <p>{error}</p>
            <p className="text-sm text-muted-foreground mt-2">Please try again later or check your connection.</p>
          </div>
        </CardContent>
      </Card>
    )
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>Top Cryptocurrencies</CardTitle>
      </CardHeader>
      <CardContent>
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead className="w-[50px]">#</TableHead>
              <TableHead>Name</TableHead>
              <TableHead className="text-right">Price</TableHead>
              <TableHead className="text-right">24h %</TableHead>
              <TableHead className="text-right hidden md:table-cell">Market Cap</TableHead>
              <TableHead className="text-right hidden md:table-cell">Volume (24h)</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {cryptocurrencies.map((crypto) => (
              <TableRow key={crypto.id}>
                <TableCell className="font-medium">{crypto.market_cap_rank}</TableCell>
                <TableCell>
                  <div className="flex items-center gap-2">
                    <img src={crypto.image || "/placeholder.svg"} alt={crypto.name} className="w-6 h-6" />
                    <span className="font-medium">{crypto.name}</span>
                    <span className="text-muted-foreground text-xs uppercase">{crypto.symbol}</span>
                  </div>
                </TableCell>
                <TableCell className="text-right font-medium">{formatCurrency(crypto.current_price)}</TableCell>
                <TableCell
                  className={`text-right ${crypto.price_change_percentage_24h > 0 ? "text-green-600" : "text-red-600"}`}
                >
                  <div className="flex items-center justify-end gap-1">
                    {crypto.price_change_percentage_24h > 0 ? (
                      <ArrowUp className="h-3 w-3" />
                    ) : (
                      <ArrowDown className="h-3 w-3" />
                    )}
                    {Math.abs(crypto.price_change_percentage_24h).toFixed(2)}%
                  </div>
                </TableCell>
                <TableCell className="text-right hidden md:table-cell">{formatMarketCap(crypto.market_cap)}</TableCell>
                <TableCell className="text-right hidden md:table-cell">
                  {formatMarketCap(crypto.total_volume)}
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </CardContent>
    </Card>
  )
}
"use client"

import { useEffect, useRef } from "react"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select"

interface PriceChartProps {
  coinId: string
  days?: number
}

export function PriceChart({ coinId, days = 7 }: PriceChartProps) {
  const chartRef = useRef<HTMLCanvasElement>(null)

  useEffect(() => {
    // In a real app, this would fetch price data and render a chart
    // using a library like Chart.js
    if (chartRef.current) {
      const ctx = chartRef.current.getContext("2d")
      if (ctx) {
        // Draw a placeholder chart
        ctx.clearRect(0, 0, chartRef.current.width, chartRef.current.height)
        ctx.beginPath()
        ctx.moveTo(0, 150)

        // Generate some random points for the chart
        for (let i = 1; i <= 10; i++) {
          const x = i * (chartRef.current.width / 10)
          const y = 50 + Math.random() * 100
          ctx.lineTo(x, y)
        }

        ctx.strokeStyle = "#7c3aed"
        ctx.lineWidth = 2
        ctx.stroke()
      }
    }
  }, [coinId, days])

  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between">
        <CardTitle>Price Chart</CardTitle>
        <Select defaultValue="7">
          <SelectTrigger className="w-[120px]">
            <SelectValue placeholder="Time Range" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="1">24 Hours</SelectItem>
            <SelectItem value="7">7 Days</SelectItem>
            <SelectItem value="30">30 Days</SelectItem>
            <SelectItem value="90">90 Days</SelectItem>
            <SelectItem value="365">1 Year</SelectItem>
          </SelectContent>
        </Select>
      </CardHeader>
      <CardContent>
        <div className="h-[300px] w-full">
          <canvas ref={chartRef} width={600} height={300} />
        </div>
      </CardContent>
    </Card>
  )
}

"use client"

import type React from "react"

import { useState } from "react"
import { Search } from "lucide-react"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"

export function SearchBar() {
  const [query, setQuery] = useState("")

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault()
    // In a real app, this would search for cryptocurrencies
    console.log("Searching for:", query)
  }

  return (
    <form onSubmit={handleSearch} className="flex w-full max-w-lg gap-2">
      <div className="relative flex-1">
        <Search className="absolute left-2.5 top-2.5 h-4 w-4 text-muted-foreground" />
        <Input
          type="search"
          placeholder="Search for a cryptocurrency..."
          className="pl-8"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
        />
      </div>
      <Button type="submit">Search</Button>
    </form>
  )
}

"use client"

import { useState, useEffect } from "react"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Loader2, TrendingUp } from "lucide-react"

interface TrendingCoin {
  id: string
  name: string
  symbol: string
  thumb: string
  price_btc: number
  score: number
}

interface TrendingResponse {
  coins: Array<{
    item: TrendingCoin
  }>
}

export function TrendingCoins() {
  const [trendingCoins, setTrendingCoins] = useState<TrendingCoin[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    const fetchTrendingCoins = async () => {
      try {
        setLoading(true)
        const response = await fetch("https://api.coingecko.com/api/v3/search/trending")

        if (!response.ok) {
          throw new Error("Failed to fetch trending coins")
        }

        const data: TrendingResponse = await response.json()
        setTrendingCoins(data.coins.map((coin) => coin.item))
      } catch (err) {
        setError(err instanceof Error ? err.message : "An unknown error occurred")
      } finally {
        setLoading(false)
      }
    }

    fetchTrendingCoins()
  }, [])

  if (loading) {
    return (
      <Card>
        <CardHeader>
          <CardTitle className="flex items-center gap-2">
            <TrendingUp className="h-5 w-5" />
            Trending Coins
          </CardTitle>
        </CardHeader>
        <CardContent className="flex justify-center items-center h-64">
          <Loader2 className="h-8 w-8 animate-spin text-muted-foreground" />
        </CardContent>
      </Card>
    )
  }

  if (error) {
    return (
      <Card>
        <CardHeader>
          <CardTitle className="flex items-center gap-2">
            <TrendingUp className="h-5 w-5" />
            Trending Coins
          </CardTitle>
        </CardHeader>
        <CardContent>
          <div className="text-center text-destructive">
            <p>{error}</p>
          </div>
        </CardContent>
      </Card>
    )
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle className="flex items-center gap-2">
          <TrendingUp className="h-5 w-5" />
          Trending Coins
        </CardTitle>
      </CardHeader>
      <CardContent>
        <ul className="space-y-4">
          {trendingCoins.slice(0, 5).map((coin) => (
            <li key={coin.id} className="flex items-center gap-3">
              <img src={coin.thumb || "/placeholder.svg"} alt={coin.name} className="w-8 h-8 rounded-full" />
              <div className="flex-1">
                <div className="font-medium">{coin.name}</div>
                <div className="text-xs text-muted-foreground uppercase">{coin.symbol}</div>
              </div>
              <div className="text-xs font-medium">{coin.price_btc.toFixed(8)} BTC</div>
            </li>
          ))}
        </ul>
      </CardContent>
    </Card>
  )
}
/** @type {import('tailwindcss').Config} */
module.exports = {
  darkMode: ["class"],
  content: [
    "./pages/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
    "./app/**/*.{ts,tsx}",
    "./src/**/*.{ts,tsx}",
    "*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: 0 },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: 0 },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
}`





