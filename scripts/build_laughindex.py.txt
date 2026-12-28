import csv
import json
import math
import os
import urllib.parse
import urllib.request
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
INPUT_CSV = ROOT / "data" / "mentions.csv"
CACHE_PATH = ROOT / "data" / "oembed_cache.json"
DIST = ROOT / "dist"
DIST.mkdir(parents=True, exist_ok=True)

AFFILIATE_TAG = os.getenv("AFFILIATE_TAG", "REPLACE_TAG")
AMAZON_HOST = os.getenv("AMAZON_HOST", "www.amazon.es")
PROVIDER = "amazon_es" if AMAZON_HOST.endswith(".es") else "amazon_com"


def check_oembed(video_id: str, cache: dict) -> tuple[bool, str]:
    if video_id in cache:
        return cache[video_id]["ok"], cache[video_id]["title"]
    url = f"https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v={video_id}&format=json"
    try:
        req = urllib.request.Request(url, headers={"User-Agent": "LaughIndexBot/1.0"})
        with urllib.request.urlopen(req, timeout=6) as resp:
            data = json.loads(resp.read().decode("utf-8"))
            ok, title = True, data.get("title", video_id)
    except Exception:
        ok, title = False, video_id
    cache[video_id] = {"ok": ok, "title": title}
    return ok, title


def aff_url(query: str) -> tuple[str, str]:
    q = (query or "").strip()
    if not q:
        q = "funny party card game"
        provider = "fallback"
    else:
        provider = PROVIDER
    params = urllib.parse.urlencode({"k": q, "tag": AFFILIATE_TAG})
    return f"https://{AMAZON_HOST}/s?{params}", provider


def main():
    cache = json.loads(CACHE_PATH.read_text(encoding="utf-8")) if CACHE_PATH.exists() else {}
    grouped = {}

    with INPUT_CSV.open(newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            vid = row["video_id"].strip()
            ym = row["ym"].strip()
            g = grouped.setdefault(
                vid,
                {
                    "months": set(),
                    "mentions": 0,
                    "humor_type": row.get("humor_type", "absurd").strip(),
                    "affiliate_query": row.get("affiliate_query", "").strip(),
                    "safe_for_work": row.get("safe_for_work", "true").lower() == "true",
                },
            )
            g["months"].add(ym)
            g["mentions"] += int(row.get("mentions", 1))

    items = []
    for vid, g in grouped.items():
        months_n = len(g["months"])
        if g["mentions"] < 3 or months_n < 2:
            continue
        ok, title = check_oembed(vid, cache)
        score = round(g["mentions"] * (1 + 0.35 * math.log1p(months_n)), 2)
        url_aff, prov = aff_url(g["affiliate_query"])
        items.append(
            {
                "video_id": vid,
                "url": f"https://www.youtube.com/watch?v={vid}",
                "title": title,
                "humor_type": g["humor_type"],
                "safe_for_work": g["safe_for_work"],
                "mentions_count": g["mentions"],
                "distinct_months": months_n,
                "first_seen_ym": min(g["months"]),
                "last_seen_ym": max(g["months"]),
                "score": score,
                "status": "active" if ok else "dead",
                "affiliate": {
                    "query": g["affiliate_query"] or "party game",
                    "provider": prov,
                    "url": url_aff,
                },
            }
        )

    CACHE_PATH.write_text(json.dumps(cache, ensure_ascii=False, indent=2), encoding="utf-8")
    active = sorted(
        [x for x in items if x["status"] == "active"],
        key=lambda x: x["score"],
        reverse=True,
    )
    (DIST / "videos.json").write_text(
        json.dumps(active, ensure_ascii=False, indent=2), encoding="utf-8"
    )

    cards = "\n".join(
        f'<article><h3><a href="{x["url"]}" target="_blank" rel="noopener">{x["title"]}</a></h3>'
        f'<p>{x["humor_type"]} · {x["mentions_count"]} citas en {x["distinct_months"]} meses · score {x["score"]}</p>'
        f'<a href="{x["affiliate"]["url"]}" target="_blank" rel="nofollow sponsored">Ver objeto relacionado</a></article>'
        for x in active[:100]
    )
    html = f"<!doctype html><meta charset=utf-8><title>LaughIndex</title><main>{cards}</main>"
    (DIST / "index.html").write_text(html, encoding="utf-8")

    digest = "\n".join(
        f"- {x['title']} ({x['url']}) -> {x['affiliate']['url']}" for x in active[:7]
    )
    (DIST / "digest.txt").write_text(digest, encoding="utf-8")


if __name__ == "__main__":
    main()