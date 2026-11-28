[![CI Status](https://github.com/Lumiwealth/lumibot/actions/workflows/cicd.yaml/badge.svg?branch=dev)](https://github.com/Lumiwealth/lumibot/actions/workflows/cicd.yaml)
[![Coverage](https://raw.githubusercontent.com/Lumiwealth/lumibot/badge/coverage.svg)](https://github.com/Lumiwealth/lumibot/actions/workflows/cicd.yaml)
[![PyPI](https://img.shields.io/pypi/v/lumibot)](https://pypi.org/project/lumibot/)
[![Downloads](https://img.shields.io/pypi/dm/lumibot?label=pypi%20downloads)](https://pypistats.org/packages/lumibot)
[![Python](https://img.shields.io/pypi/pyversions/lumibot)](https://pypi.org/project/lumibot/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

# LumiBot AI Trading

**Yapay zekâ alım-satım ajanları oluşturun. Geriye dönük test edin. Aynı stratejiyle işlem yapın.**

LumiBot, alım-satım botları oluşturmak için **ücretsiz, açık kaynaklı bir Python çerçevesidir**.
Kendi alım-satım kurallarınızı yazın, yapay zekâ ajanlarının karar vermesini sağlayın veya her ikisini birleştirin.
Geçmiş veriler üzerinde geriye dönük test (backtest) yapın, işlemleri ve sonuçları inceleyin ve aynı
strateji sınıfını desteklenen bir aracı kurumla sanal (paper) veya canlı işlemler için kullanın.

**Tam belgeler:** [lumibot.lumiwealth.com](https://lumibot.lumiwealth.com/?utm_source=github&utm_medium=readme&utm_campaign=lumibot&utm_content=top_docs_link) · **Yönetilen bulut:** [BotSpot.trade](https://botspot.trade/sales?showLogin=1&utm_source=github&utm_medium=readme&utm_campaign=lumibot&utm_content=top_text_link&sample=lumibot_readme_deploy) · **MCP:** [Yapay zekâ kodlama ajanları için BotSpot](https://botspot.trade/agents?utm_source=github&utm_medium=readme&utm_campaign=lumibot&utm_content=top_mcp_link)

Bu sayfayı şu dillerde okuyun: [English](README.md) · [中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt.md) · [Русский](README.ru.md) · **Türkçe**

## Neden LumiBot?

- **Yerel yapay zekâ alım-satımı:** ajanlar istemlerinizden araştırma yapar, akıl yürütür ve emir verir.
- **İşlem yapmadan önce geriye dönük test:** yapay zekâ kararlarını ve Python kurallarını grafikler, işlemler ve günlüklerle geçmiş veriler üzerinde değerlendirin.
- **Geriye dönük test ve işlem için aynı strateji:** strateji sınıfınızı koruyun; veri kaynağını ve aracı kurum çalıştırıcısını değiştirin.
- **Birden çok varlık sınıfı:** [desteklenen aracı kurumlar](https://lumibot.lumiwealth.com/brokers.all.html) aracılığıyla hisse senetleri, opsiyonlar, vadeli işlemler, forex, kripto ve tahmin piyasaları.
- **Ücretsiz temel veriler:** her tarihte bilindiği şekliyle SEC gelir tabloları, bilançolar, nakit akışı ve hazır oranlar (F/K, kâr marjları, büyüme), böylece geriye dönük testler asla geleceği görmez. [Temel veriler](https://lumibot.lumiwealth.com/fundamentals.html).
- **Karar bir aracı kuruma ulaşır.** Emirleri, gerçekleşmeleri ve karar kayıtlarını inceleyin. [Yürütme nasıl çalışır](https://lumibot.lumiwealth.com/execution_gap.html).

## Yapay zekâ asistanınızı bağlayın

**BotSpot MCP ile daha hızlı geliştirin.** Claude, ChatGPT, Codex, Cursor, VS Code veya
MCP uyumlu başka bir asistan LumiBot stratejileri yazmanıza ve test etmenize yardımcı olabilir.
Kodlama asistanınız kodu oluşturur; yapay zekâ tabanlı bir stratejinin **içindeki** ajanlar ise
çalışırken alım-satım kararlarını verir.

Şunlar için ücretsiz [BotSpot MCP](https://botspot.trade/agents?utm_source=github&utm_medium=readme&utm_campaign=lumibot&utm_content=top_mcp_free)'yi bağlayın:

- **Beceriler:** LumiBot stratejileri oluşturun.
- **Ücretsiz veriler:** haberler, ekonomi ve SEC bildirimleri.
- **Geriye dönük testler:** testleri çalıştırın ve grafikleri, işlemleri ve günlükleri inceleyin.
- **Bulut barındırma:** botları bir zamanlamaya göre çalıştırın.
- **Topluluk:** fikirlerinizi paylaşın ve diğer geliştiricilerden öğrenin.
- **Pazar yeri:** stratejileri keşfedin ve yayınlayın.
- **Aracı kurum bağlantısı:** hesapları BotSpot üzerinden bağlayın.

**[Yapay zekâ asistanınızı bağlayın](https://botspot.trade/agents)**

Bağlanmak ücretsizdir; barındırılan kullanım planınıza bağlıdır.
Yerel kodlama yardımı için ücretsiz [LumiBot trading skills](https://github.com/Lumiwealth/lumibot-trading-skills) paketini yükleyin.
Çalışan stratejinizin ajanları da araştırma araçları edinebilir:
[onlara BotSpot MCP süper güçleri verin](#strategy-botspot-research).

## Strateji oluşturmanın üç yolu

- **[Yapay zekâ tabanlı stratejiler](#ilk-yapay-zekâ-geriye-dönük-testinizi-çalıştırın):** alım-satım ajanları için istemler yazın.
- **[Python stratejileri](#bir-stratejiyi-geriye-dönük-test-edin):** kurallarınızı Python'da yazın.
- **[Hibrit stratejiler](#hibrit-bir-strateji-oluşturun):** Python kurallarını ve yapay zekâ kararlarını birleştirin.

## İlk yapay zekâ geriye dönük testinizi çalıştırın

**Alım-satım kuralları istemde yer alır.** Ajanın ne yaptığını değiştirmek için aşağıdaki `system_prompt` değerini düzenleyin.
`initialize()` bunu bir kez oluşturur; `on_trading_iteration()` her yinelemede çağırır. Bu örnekte alım-satım
kararlarını veren ve emirleri ileten bir ajan bulunur.

Python 3.10+ kullanın. Bu örnek Yahoo günlük fiyatlarını ve bir OpenAI modelini kullanır;
model çağrıları ücretlendirilir.

```bash
pip install lumibot
export OPENAI_API_KEY="your-openai-api-key"
```

`my_ai_strategy.py` olarak kaydedin:

```python
from datetime import datetime
from lumibot.backtesting import YahooDataBacktesting
from lumibot.strategies import Strategy


class MyAIStrategy(Strategy):
    def initialize(self):
        self.sleeptime = "1D"
        self.agents.create(
            name="trader",
            default_model="openai/gpt-6-luna",
            reasoning_effort="medium",
            allow_trading=True,
            system_prompt=(
                "Trade SPY using its last 20 completed daily bars. "
                "Buy when the latest completed close is above their average; "
                "sell an existing position when it is below. Otherwise hold. "
                "Keep the position at or below 10% of portfolio value. "
                "Check cash, positions and open orders before acting. "
                "No shorting or leverage. Do not duplicate pending orders. "
                "Use only information available as of the strategy time."
            ),
        )

    def on_trading_iteration(self):
        self.agents["trader"].run(
            task_prompt="Review SPY, apply your rules and verify any orders.",
            context={"as_of": self.get_datetime().isoformat()},
        )


if __name__ == "__main__":
    MyAIStrategy.backtest(
        YahooDataBacktesting,
        datetime(2026, 4, 6),
        datetime(2026, 4, 11),
        budget=100_000,
        benchmark_asset="SPY",
    )

```

```bash
python my_ai_strategy.py
```

Kararları, emirleri ve geriye dönük test grafiklerini inceleyin. Bu, API'yi göstermektedir;
bu alım-satım kuralının kârlı olduğu iddiası değildir.

Eksiksiz bir iki ajanlı ekip için [araştırmacı ve yatırımcı örneğini okuyun](lumibot/example_strategies/ai_researcher_trader.py) ve [adım adım kılavuzunu takip edin](https://lumibot.lumiwealth.com/agents_quickstart.html):

```bash
python -m lumibot.example_strategies.ai_researcher_trader
```

**Kayıtlı çalıştırma (Gemini ile yapılmıştır):** mevcut iki ajanlı örnek [kaynak, kararlar ve işlem kayıtlarına](docs/assets/ai-trading/spy-20260913/README.md) sahiptir. Bunlar yukarıdaki tek ajanlı örnekten ayrı, geçmiş sonuçlardır.

<a id="strategy-botspot-research"></a>

### Ajanlarınıza süper güçler verin — ücretsiz

**LumiBot stratejinize BotSpot MCP ekleyin.** Yapay zekâ ajanlarınız tek bir ücretsiz bağlantı üzerinden
ekonomik verilere, haberlere ve SEC belgelerine, Pazar Yeri stratejilerine ve Topluluk bilgisine erişir.

<p align="center">
  <img src="docs/assets/readme/botspot_mcp_superpowers.png" alt="BotSpot MCP, LumiBot ajanlarına Araştırma, Pazar Yeri ve Topluluk araçları sunar. Bağlanmak ücretsizdir." width="640">
</p>

BotSpot'u Codex, Claude Code veya Cursor'a zaten bağladınız mı? Ona şunu söyleyin:
**"Connect this LumiBot project to BotSpot MCP."** Anahtarı oluşturup ayarları sizin için
kaydedebilir. **[Ajanlarınıza süper güçler verin](https://lumibot.lumiwealth.com/botspot_mcp.html)**.

Veya `my_ai_strategy.py` dosyasının bulunduğu dizinden bağlanın:

```bash
lumibot connect botspot
python my_ai_strategy.py
```

İstendiğinde BotSpot oturum açmasını onaylayın. Bağlantı,
`BOTSPOT_RESEARCH_MCP_URL` ve `BOTSPOT_RESEARCH_MCP_TOKEN` değişkenlerini projenizin
`.env` dosyasına kaydeder. LumiBot bunları yükler ve `self.agents.create(...)` bir ajan oluşturduğunda
araştırma araçlarını **otomatik olarak** ekler. Bu dosyayı Git dışında tutun.

Ajana neyi araştıracağını söyleyin. Örneğin `system_prompt` değerine şunu ekleyin:

```text
Use BotSpot research tools to find evidence relevant to this strategy.
Cite sources and dates, explain data gaps, and use only information
available at the strategy time.
```

[Bağlantı rehberi](https://lumibot.lumiwealth.com/botspot_mcp.html) asistan destekli kurulumu,
elle anahtar ayarlarını ve kullanılabilir araştırma araçlarını açıklar.

## Bir stratejiyi geriye dönük test edin

Bu geleneksel, kural tabanlı bir stratejidir: ilk yinelemede 10 AAPL hissesi satın al ve elde tut. Yahoo geçmiş fiyatlarını kullanır, internet erişimi gerektirir ve hiç yapay zekâ çağrısı yapmaz. Python 3.10 veya üzerini kullanın.

```bash
pip install lumibot
```

Bunu `my_strategy.py` olarak kaydedin:

```python
from datetime import datetime
from lumibot.strategies import Strategy
from lumibot.backtesting import YahooDataBacktesting

class MyStrategy(Strategy):
    def on_trading_iteration(self):
        if self.first_iteration:
            aapl = self.create_order("AAPL", 10, "buy")
            self.submit_order(aapl)

MyStrategy.backtest(
    YahooDataBacktesting,
    datetime(2023, 1, 1),
    datetime(2024, 1, 1),
)
```

```bash
python my_strategy.py
```

## Hibrit bir strateji oluşturun

Doğrudan kontrol etmek istediğiniz kurallar için Python'ı, yönetmesini istediğiniz araştırma veya karar için
bir ajanı kullanın. Bir hareketli ortalama girişi salt okunur bir risk incelemesini tetikleyebilir; Python
yapılandırılmış yanıtı kontrol eder, pozisyonu boyutlandırır ve emri gönderir. Bu inceleyicinin `allow_trading=False`
ayarını yapın. [Hibrit akışı](https://lumibot.lumiwealth.com/agents_flows.html) ve
[yapılandırılmış yanıt örneklerini](https://lumibot.lumiwealth.com/agents_quickstart.html) inceleyin.

## Temel verilere göre hisse tarama

Her strateji, API anahtarı olmadan SEC bildirimlerinden ücretsiz anlık (point-in-time) temel veriler alır. Bir
geriye dönük testte her sayı, yatırımcıların o gün görebildiği sayıdır: daha sonraki bildirimler yoktur, halka
açılmadan önceki düzeltmeler yoktur ve hisse bölünmeleri boyunca doğru kalan oranlar vardır.

```python
def on_trading_iteration(self):
    table = self.fundamentals.get_metrics_table(
        ["AAPL", "MSFT", "NVDA"], ["pe_ratio", "revenue_growth_yoy", "debt_to_equity"]
    )
    cheap_growers = table[(table["pe_ratio"] < 40) & (table["revenue_growth_yoy"] > 0.10)]
```

Hesaplanamayan bir metrik `None` olur ve `get_metrics(...)["reasons"]` nedenini belirtir.
Tablolar, bildirilen herhangi bir veri ve bildirimlerin kendileri [temel veri rehberindedir](https://lumibot.lumiwealth.com/fundamentals.html).
Yapay zekâ ajanlarınız ayrıca [ücretsiz BotSpot MCP](https://lumibot.lumiwealth.com/botspot_mcp.html) aracılığıyla bildirimleri,
haberleri ve ekonomik verileri okuyabilir ve [BotSpot](https://botspot.trade) sizin için bir temel veri stratejisi oluşturabilir, geriye dönük test edebilir ve çalıştırabilir.

## Aynı stratejiyi sanal aracı kurum ile çalıştırın

Geriye dönük test çalıştıktan sonra `MyStrategy` sınıfını koruyun ve sondaki `MyStrategy.backtest(...)` çağrısını bir aracı kurum çalıştırıcısıyla değiştirin. Bu örnek Alpaca sanal (paper) alım-satımını kullanır:

```bash
export ALPACA_API_KEY='your-alpaca-key'
export ALPACA_API_SECRET='your-alpaca-secret'
export ALPACA_IS_PAPER=true
python my_strategy.py
```

```python
import os
from lumibot.brokers import Alpaca
from lumibot.traders import Trader

ALPACA_CONFIG = {
    "API_KEY": os.environ["ALPACA_API_KEY"],
    "API_SECRET": os.environ["ALPACA_API_SECRET"],
    "PAPER": os.environ.get("ALPACA_IS_PAPER", "true").lower() != "false",
}

broker = Alpaca(ALPACA_CONFIG)
strategy = MyStrategy(broker=broker)

trader = Trader()
trader.add_strategy(strategy)
trader.run_all()
```

Sanal işlemlerle başlayın. Canlı işlemlere hazır olduğunuzda aynı strateji sınıfını kullanın ve aracı kurum hesabınızı/yapılandırmanızı bilinçli olarak değiştirin.

Tam kurulum rehberleri, aracı kurum eğitimleri, yapay zekâ ajanı belgeleri, örnekler ve dağıtım notları için **[Lumibot belgelerini](https://lumibot.lumiwealth.com/)** kullanın.

## LumiBot'u Keşfedin

- [Python stratejileri](https://lumibot.lumiwealth.com/examples.html) ve [Yapay zekâ stratejileri](https://lumibot.lumiwealth.com/agents_examples.html)
- [Strateji API'si](https://lumibot.lumiwealth.com/strategy_api_overview.html), [veri kaynakları](https://lumibot.lumiwealth.com/backtesting.html) ve [aracı kurumlar](https://lumibot.lumiwealth.com/brokers.all.html)
- [Temel veriler (SEC bildirimleri)](https://lumibot.lumiwealth.com/fundamentals.html) ve [makro veriler](https://lumibot.lumiwealth.com/macro_data.html)
- [Çerçeveleri karşılaştırın](https://lumibot.lumiwealth.com/ai_trading_project_comparison.html) ve [Backtrader'dan geçiş yapın](docsrc/MIGRATING_FROM_BACKTRADER.rst)
- `lumibot demo` ve `lumibot init` dahil [CLI kurulumu](https://lumibot.lumiwealth.com/cli.html)
- [Yerel olarak çalıştırın veya dağıtın](https://lumibot.lumiwealth.com/deployment.html) ve [nakit muhasebesi](https://lumibot.lumiwealth.com/cash_accounting.html)

## İlk yapay zekâ alım-satım botunuzu oluşturmak için yardıma mı ihtiyacınız var?

LumiBot'un yaratıcısı Rob Grzesik ile **[ücretsiz mücadeleye katılın](https://botspot.trade/challenges?utm_source=github&utm_medium=readme&utm_campaign=lumibot_ai_trading&utm_content=free_challenge)**. Eğitimi takip edin ve bir fikri yapay zekâ alım-satım stratejisine nasıl dönüştüreceğinizi öğrenin.

<p align="center">
<a href="https://botspot.trade/challenges?utm_source=github&utm_medium=readme&utm_campaign=lumibot_ai_trading&utm_content=free_challenge_image"><img src="docs/assets/ai-trading/free-challenge.png" alt="Rob Grzesik ile ilk yapay zekâ alım-satım botunuzu oluşturun. ÜCRETSİZ mücadeleye katılın." width="640"></a>
</p>

Daha derin bir eğitim mi arıyorsunuz? [AI Trading Bootcamp'i keşfedin](https://botspot.trade/courses/ai-trading-bootcamp?utm_source=github&utm_medium=readme&utm_campaign=lumibot_ai_trading&utm_content=bootcamp). Barındırılan bir çalışma alanını mı tercih edersiniz? [BotSpot'u keşfedin](https://botspot.trade/agents?utm_source=github&utm_medium=readme&utm_campaign=lumibot_ai_trading&utm_content=hosted).

<p align="center">
  <strong>🌐 Topluluk</strong><br><br>
  <a href="https://www.reddit.com/r/BotSpotTrade/"><img src="docs/assets/community/reddit.svg" alt="Reddit" width="20" height="20"> Reddit Topluluğu</a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://discord.gg/4R9j6T3PN8"><img src="docs/assets/community/discord.svg" alt="Discord" width="20" height="20"> Discord Topluluğu</a>
</p>


## Proje Büyümesi

<a href="https://www.star-history.com/?repos=Lumiwealth%2Flumibot&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://lumibot-star-history.lumiwealth.workers.dev/chart.svg?theme=dark&amp;v=20260802" />
   <source media="(prefers-color-scheme: light)" srcset="https://lumibot-star-history.lumiwealth.workers.dev/chart.svg?theme=light&amp;v=20260802" />
   <img alt="Canlı LumiBot Yıldız Geçmişi Grafiği" src="https://lumibot-star-history.lumiwealth.workers.dev/chart.svg?theme=light&amp;v=20260802" />
 </picture>
</a>

## AI Bootcamp

Yapay zekâ kullanarak alım-satım stratejileri oluşturmayı, geriye dönük test etmeyi ve dağıtmayı öğrenin. 2.400'den fazla yatırımcıya katılın.

<p align="center">
  <a href="https://botspot.trade/courses/ai-trading-bootcamp?utm_source=github&utm_medium=readme&utm_campaign=lumibot_ai_trading&utm_content=readme_bootcamp_image">
    <img src="docs/assets/ai-trading/rob-bootcamp-teams.png" alt="Rob Grzesik, LumiBot'un yaratıcısı. AI Trading Bootcamp'i keşfedin" width="640">
  </a>
</p>

## Katkıda Bulunma

Katkılarınızı bekliyoruz! Başlamanıza yardımcı olacak bir video: [Videoyu İzleyin](https://youtu.be/Huz6VxqafZs)

**Adımlar:**
1. Depoyu klonlayın
2. Yeni bir dal oluşturun: `git switch -c my-feature`
3. Geliştirme bağımlılıklarını yükleyin: `pip install -r requirements_dev.txt && pip install -e .`
4. Değişikliklerinizi yapın
5. Testleri çalıştırın: `pytest`
6. Bir pull request oluşturun

## Testleri Çalıştırma

```bash
pytest                          # Tüm testleri çalıştır
pytest tests/test_asset.py      # Belirli bir test dosyasını çalıştır
coverage run; coverage report   # Kod kapsamını göster
```

## Uzak Önbellek Yapılandırması

Lumibot yerel parquet önbelleklerini AWS S3'e yansıtabilir. Yapılandırma için `docs/remote_cache.md` dosyasına bakın.

## Mimari Belgeleri

- [Geriye Dönük Test Mimarisi](docs/BACKTESTING_ARCHITECTURE.md) - Yahoo, ThetaData, Polygon için veri akışı diyagramları
- [Kabul Geriye Dönük Testleri](docs/ACCEPTANCE_BACKTESTS.md) - Uçtan uca kabul paketi
- [Ortam Değişkenleri](docsrc/environment_variables.rst) - Yapılandırılabilir tüm ortam değişkenleri
- [Değişiklik Günlüğü](CHANGELOG.md) - Sürüm notları
- [Yapay Zekâ Asistanı Rehberi](CLAUDE.md) - Yapay zekâ kodlama asistanları için talimatlar
- [Üretim Güvenliği](AGENTS.md) - ThetaData ve üretim kuralları

## Sorumluluk Reddi

Bu yazılım yalnızca eğitim ve bilgilendirme amaçlı sağlanmaktadır. Finansal tavsiye değildir ve herhangi bir menkul kıymeti alma veya satma önerisi teşkil etmez. Lumibot ve BotSpot kayıtlı aracı kurum veya finansal danışman değildir. Algoritmik alım-satım, ilk yatırımınızdan daha büyük kayıplar olasılığı da dahil olmak üzere önemli ölçüde kayıp riski içerir. Yazılım hataları ve kusurları hızlı finansal kayıplara yol açabilir. Geçmiş geriye dönük test performansı gelecekteki sonuçları garanti etmez. Bu yazılımı riski kendinize ait olmak üzere kullanın. İşlem yapmayı seçtiğiniz varlıklarla ilgili yürürlükteki tüm yasa ve düzenlemelere uymaktan yalnızca siz sorumlusunuz.

Bağlı kuruluş açıklaması: ThetaData dahil bazı sağlayıcı bağlantıları veya promosyon kodları LumiBot'un sürekli geliştirilmesini destekleyebilir.

## Lisans

GNU Genel Kamu Lisansı v3.0 - [Lisansı Görüntüle](LICENSE)

## Katkıda Bulunun

Yeniden üretilebilir hatalar, örnekler, testler ve odaklı pull request'ler için [CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bakın. LumiBot işinize yarıyorsa depoya yıldız verin ve başka bir geliştiriciyle bir örnek paylaşın.
