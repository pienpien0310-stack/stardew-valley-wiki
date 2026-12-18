# stardew-valley-wiki
A Traditional Chinese Stardew Valley encyclopedia featuring villagers, gifts, items, and festivals. A pixel-art inspired guide for players.
from pathlib import Path
import json

villagers = [
("肯特","Kent","春季 4 日","柳巷 1 號","烤榛果、蕨菜燉飯","kent-portrait-158fc1.webp","https://stardew.gs/villagers/kent/"),
("劉易斯","Lewis","春季 7 日","鎮長莊園","辣椒、綠茶、蔬菜什錦、糖蜜山藥、秋日恩賜","lewis-portrait-0bc936.webp","https://stardew.gs/villagers/lewis/"),
("文森特","Vincent","春季 10 日","柳巷 1 號","葡萄、蝸牛、粉紅蛋糕、蔓越莓糖果、薑汁汽水、青蛙蛋","vincent-portrait-80978a.webp","https://stardew.gs/villagers/vincent/"),
("海莉","Haley","春季 14 日","柳巷 2 號","椰子、向日葵、粉紅蛋糕、水果沙拉","haley-portrait-3a11c7.webp","https://stardew.gs/villagers/haley/"),
("潘姆","Pam","春季 18 日","巴士站旁拖車","防風草、啤酒、淡啤酒、蜂蜜酒、仙人掌果子、防風草湯、糖蜜山藥","pam-portrait-eb0148.webp","https://stardew.gs/villagers/pam/"),
("謝恩","Shane","春季 20 日","瑪妮牧場","啤酒、辣椒、披薩、辣椒爆炒","shane-portrait-7e377d.webp","https://stardew.gs/villagers/shane/"),
("皮埃爾","Pierre","春季 26 日","皮埃爾的雜貨店","炸魷魚、價格目錄","pierre-portrait-9749f6.webp","https://stardew.gs/villagers/pierre/"),
("艾蜜莉","Emily","春季 27 日","柳巷 2 號","羊毛、布料、紫水晶、黃水晶、海藍寶石、玉石、紅寶石、翡翠、鸚鵡蛋","emily-portrait-16fab4.webp","https://stardew.gs/villagers/emily/"),
("賈斯","Jas","夏季 4 日","瑪妮牧場","仙女玫瑰、粉紅蛋糕、李子布丁、古物娃娃、仙女盒","jas-portrait-534a0d.webp","https://stardew.gs/villagers/jas/"),
("格斯","Gus","夏季 8 日","星之果實酒吧","鑽石、魚肉塔可、橙子、蝸牛、熱帶咖哩","gus-portrait-06210d.webp","https://stardew.gs/villagers/gus/"),
("瑪魯","Maru","夏季 10 日","山區木匠店","花椰菜、草莓、金錠、銥錠、鑽石、電池組","maru-portrait-93d6b0.webp","https://stardew.gs/villagers/maru/"),
("艾利克斯","Alex","夏季 13 日","河路 1 號","完整早餐、鮭魚晚餐、敏捷傑克、厚實傑克","alex-portrait-52a7bf.webp","https://stardew.gs/villagers/alex/"),
("山姆","Sam","夏季 17 日","柳巷 1 號","仙人掌果子、披薩、楓糖棒、虎眼石","sam-portrait-ad6c22.webp","https://stardew.gs/villagers/sam/"),
("德米特里厄斯","Demetrius","夏季 19 日","山區木匠店","豆類火鍋、冰淇淋、米布丁、草莓","demetrius-portrait-1ddf4b.webp","https://stardew.gs/villagers/demetrius/"),
("矮人","Dwarf","夏季 22 日","礦坑入口右側","紫水晶、黃水晶、海藍寶石、翡翠、紅寶石、玉石、萬象晶球","dwarf-portrait-ebea2c.webp","https://stardew.gs/villagers/dwarf/"),
("威利","Willy","夏季 24 日","海灘魚店","鯰魚、南瓜、蜂蜜酒、海參、章魚、鱘魚","willy-portrait-8bec19.webp","https://stardew.gs/villagers/willy/"),
("里奧","Leo","夏季 26 日","姜島（後期搬至山區）","鴨毛、芒果、鴕鳥蛋、鸚鵡蛋、波伊","leo-portrait-f993e0.webp","https://stardew.gs/villagers/leo/"),
("潘妮","Penny","秋季 2 日","河邊拖車","甜瓜、罌粟、鑽石、翡翠、沙魚、根莖拼盤","penny-portrait-e6926a.webp","https://stardew.gs/villagers/penny/"),
("艾利歐特","Elliott","秋季 5 日","海灘小屋","鴨毛、石榴、龍蝦、魷魚墨汁、蟹黃糕、椰汁湯","elliott-portrait-adb148.webp","https://stardew.gs/villagers/elliott/"),
("喬迪","Jodi","秋季 11 日","柳巷 1 號","鑽石、煎餅、巧克力蛋糕、蔬菜什錦、脆皮鱸魚","jodi-portrait-bde292.webp","https://stardew.gs/villagers/jodi/"),
("阿比蓋爾","Abigail","秋季 13 日","皮埃爾的雜貨店","紫水晶、河豚、巧克力蛋糕、香辣鰻魚、南瓜、黑莓脆餅、香蕉布丁","abigail-portrait-c777ae.webp","https://stardew.gs/villagers/abigail/"),
("桑迪","Sandy","秋季 15 日","卡利科沙漠綠洲","黃水仙、甜豌豆、番紅花、芒果糯米飯","sandy-portrait-23bd55.webp","https://stardew.gs/villagers/sandy/"),
("瑪妮","Marnie","秋季 18 日","煤礦森林牧場","鑽石、粉紅蛋糕、南瓜派、農夫午餐","marnie-portrait-8ede4d.webp","https://stardew.gs/villagers/marnie/"),
("羅賓","Robin","秋季 21 日","山區木匠店","山羊乳酪、桃子、義大利麵、木匠的秘密","robin-portrait-d43102.webp","https://stardew.gs/villagers/robin/"),
("喬治","George","秋季 24 日","河路 1 號","韭蔥、炒蘑菇","george-portrait-c83f9f.webp","https://stardew.gs/villagers/george/"),
("科羅布斯","Krobus","冬季 1 日","下水道","南瓜、野山葵、虛空蛋、虛空蛋黃醬、鑽石、銥錠","krobus-portrait-4c7b30.webp","https://stardew.gs/villagers/krobus/"),
("萊納斯","Linus","冬季 3 日","礦坑西側帳篷","山藥、椰子、仙人掌果子、藍莓塔、海之菜餚","linus-portrait-6cf207.webp","https://stardew.gs/villagers/linus/"),
("卡洛琳","Caroline","冬季 7 日","皮埃爾的雜貨店","綠茶、夏季亮片、魚肉塔可、熱帶咖哩","caroline-portrait-f8b4a0.webp","https://stardew.gs/villagers/caroline/"),
("賽巴斯汀","Sebastian","冬季 10 日","山區木匠店地下室","冰封之淚、黑曜石、生魚片、南瓜湯、虛空蛋","sebastian-portrait-05f6b3.webp","https://stardew.gs/villagers/sebastian/"),
("哈維","Harvey","冬季 14 日","鵜鶘鎮診所","咖啡、醃菜、葡萄酒、松露油、超級餐點","harvey-portrait-7d670c.webp","https://stardew.gs/villagers/harvey/"),
("法師","Wizard","冬季 17 日","法師塔","紫蘑菇、太陽精華、虛空精華、超級海參","wizard-portrait-5e4128.webp","https://stardew.gs/villagers/wizard/"),
("艾芙琳","Evelyn","冬季 20 日","河路 1 號","鬱金香、甜菜、仙女玫瑰、鑽石、巧克力蛋糕","evelyn-portrait-c05d42.webp","https://stardew.gs/villagers/evelyn/"),
("莉亞","Leah","冬季 23 日","煤礦森林小屋","山羊乳酪、沙拉、葡萄酒、松露、炒蔬菜","leah-portrait-8d509f.webp","https://stardew.gs/villagers/leah/"),
("克林特","Clint","冬季 26 日","鵜鶘鎮鐵匠鋪","紫水晶、黃水晶、海藍寶石、翡翠、紅寶石、玉石、金錠、銥錠","clint-portrait-5b3edf.webp","https://stardew.gs/villagers/clint/"),
]

items = [
("防風草","農作物","🥕","春季","春季種植防風草種子，4 天成熟。","食用、販售、料理；春季作物收集包。","parsnip"),
("馬鈴薯","農作物","🥔","春季","春季種子店購買馬鈴薯種子。","販售、料理、春季作物收集包。","potato"),
("草莓","農作物","🍓","春季","彩蛋節攤位購買種子，春季種植。","多次收成；販售、果醬、果酒。","strawberry"),
("花椰菜","農作物","🥦","春季","春季種植花椰菜種子。","販售、料理、春季作物收集包。","cauliflower"),
("藍莓","農作物","🫐","夏季","夏季種植藍莓種子。","多次收成；販售、果醬、果酒。","blueberry"),
("甜瓜","農作物","🍈","夏季","夏季種植甜瓜種子。","販售、料理、夏季作物收集包。","melon"),
("啤酒花","農作物","🌿","夏季","夏季種植啤酒花種子，成熟後每日收成。","放入小桶製作淡啤酒。","hops"),
("南瓜","農作物","🎃","秋季","秋季種植南瓜種子。","販售、南瓜湯、南瓜派、秋季作物收集包。","pumpkin"),
("蔓越莓","農作物","🔴","秋季","秋季種植蔓越莓種子。","多次收成；販售、果醬、果酒。","cranberries"),
("古代水果","農作物","🍇","春、夏、秋","種植古代種子；溫室可全年生長。","高價作物，可製成果醬或果酒。","ancient-fruit"),
("黃水仙","採集品","🌼","春季","春季在山區、森林、鎮上等地採集。","送禮、販售、春季採集包。","daffodil"),
("蒲公英","採集品","🌻","春季","春季地面採集。","料理、送禮、販售。","dandelion"),
("韭蔥","採集品","🥬","春季","春季在山區、森林與巴士站附近採集。","送禮、料理、販售。","leek"),
("野山葵","採集品","🌱","春季","春季地面採集。","料理、送禮、販售。","wild-horseradish"),
("葡萄","採集品","🍇","夏季","夏季在地面採集；也可種植葡萄。","送禮、料理、果凍／果酒。","grape"),
("甜豌豆","採集品","🌸","夏季","夏季地面採集。","送禮、販售。","sweet-pea"),
("黑莓","採集品","🫐","秋季","秋季黑莓季期間灌木採集。","料理、送禮、販售。","blackberry"),
("榛果","採集品","🌰","秋季","秋季地面採集或搖樹。","料理、送禮、販售。","hazelnut"),
("冬根","採集品","🥔","冬季","冬季鋤地挖掘點取得。","冬季採集包、料理。","winter-root"),
("雪山藥","採集品","🍠","冬季","冬季鋤地挖掘點取得。","冬季採集包、料理。","snow-yam"),
("鯰魚","魚類","🐟","春、秋（雨天）","春秋雨天於河流釣魚，特定時段出現。","魚缸收集包、料理、魚塘。","catfish"),
("鱸魚","魚類","🐟","全年","湖泊釣魚；時間與天氣依地點。","料理、販售、魚缸收集包。","largemouth-bass"),
("鯉魚","魚類","🐠","春、夏、秋","多個淡水地點可釣到。","料理、販售、魚塘。","carp"),
("河豚","魚類","🐡","夏季","晴天中午至下午於海邊釣魚。","特殊收集包、料理；阿比蓋爾最愛。","pufferfish"),
("鮭魚","魚類","🐟","秋季","秋季於河流釣魚。","料理、收集包、販售。","salmon"),
("鱘魚","魚類","🐟","夏、冬","山間湖泊釣魚。","魚籽可製魚子醬；魚缸收集包。","sturgeon"),
("海參","魚類","🪸","夏、秋","海邊特定時段釣魚。","海泡布丁等料理；部分居民喜愛。","sea-cucumber"),
("龍蝦","海產","🦞","全年","海邊蟹籠捕獲。","龍蝦濃湯、海鮮料理、收集包。","lobster"),
("海膽","海產","🦔","全年","海灘潮池區採集（修復木橋後）。","染料、販售、送禮。","sea-urchin"),
("木材","資源","🪵","全年","斧頭砍樹、樹樁與原木。","建築、工具升級、製作。","wood"),
("硬木","資源","🪵","全年","銅斧以上砍大樹樁、原木；秘密森林可取得。","高階建築與製作材料。","hardwood"),
("石頭","資源","🪨","全年","十字鎬敲碎石頭與礦脈。","建築、製作、熔爐。","stone"),
("煤炭","資源","⚫","全年","礦坑採集、木炭窯或怪物掉落。","熔煉金屬錠、製作。","coal"),
("纖維","資源","🌾","全年","鐮刀收割雜草或種植纖維種子。","稻草人、茶苗等製作。","fiber"),
("銅礦石","資源","🟠","全年","礦坑銅礦脈採集。","熔爐製作銅錠。","copper-ore"),
("鐵礦石","資源","⚙️","全年","礦坑鐵礦脈採集。","熔爐製作鐵錠。","iron-ore"),
("金礦石","資源","🟡","全年","礦坑金礦脈採集。","熔爐製作金錠。","gold-ore"),
("銥礦石","資源","🟣","全年","頭骨洞穴、採石場、姜島火山等地。","熔煉銥錠，用於高階工具與製作。","iridium-ore"),
("紫水晶","礦物","💎","全年","礦坑紫水晶礦點、晶球等。","送禮、博物館捐贈、販售。","amethyst"),
("五彩碎片","礦物","🌈","全年","頭骨洞穴、採石場、礦坑等稀有取得。","銀河武器、特殊交易與捐贈。","prismatic-shard"),
("鑽石","礦物","💎","全年","寶石礦點、晶球、複製寶石機等。","送禮、販售、製作。","diamond"),
("蛋黃醬","工匠製品","🥚","全年","將雞蛋放入蛋黃醬機。","販售、料理、送禮。","mayonnaise"),
("起司","工匠製品","🧀","全年","將牛奶放入起司壓酪機。","販售、料理、恢復體力。","cheese"),
("蜂蜜","工匠製品","🍯","春、夏、秋","蜂房放置在花朵附近可生產花蜜蜂蜜。","販售、製作蜂蜜酒。","honey"),
("果醬","工匠製品","🫙","全年","將水果放入罐頭瓶。","提高作物售價；販售或送禮。","jelly"),
("葡萄酒","工匠製品","🍷","全年","將水果放入小桶。","高價販售；可放入酒窖熟成。","wine"),
("熔爐","製作物","🔥","全年","取得配方後使用銅礦石、石頭與煤炭製作。","將礦石熔煉成金屬錠。","furnace"),
("稻草人","製作物","🌾","全年","耕種等級 1 解鎖製作配方。","保護附近作物免受烏鴉啄食。","scarecrow"),
("灑水器","製作物","💧","全年","耕種等級 2 解鎖配方。","每天自動澆灌周圍 4 格。","sprinkler"),
("高級灑水器","製作物","💦","全年","耕種等級 6 解鎖配方。","每天自動澆灌周圍 8 格。","quality-sprinkler"),
("雞舍","建築","🏠","全年","找木匠羅賓支付金錢與材料建造。","飼養雞等家禽；可升級成大雞舍、豪華雞舍。","coop"),
("畜棚","建築","🐄","全年","找木匠羅賓支付金錢與材料建造。","飼養牛、山羊、綿羊、豬等動物。","barn"),
("筒倉","建築","🌾","全年","找木匠羅賓建造。","儲存割草取得的乾草，供動物食用。","silo"),
("果樹","農作物","🌳","全年","購買樹苗並種植在 3×3 空地中央。","成熟後依季節每日產出水果。","fruit-trees"),
]

categories = [
("蔬菜","Vegetable",26),("水果","Fruit",27),("花卉","Flower",8),("採集品","Forage",18),("魚類","Fish",77),
("料理","Cooking",85),("工匠製品","Artisan Goods",27),("動物產品","Animal Product",12),("種子","Seed",68),
("製作材料／配方","Crafting",17),("資源","Resource",21),("礦物","Mineral",53),("怪物掉落","Monster Loot",5),
("肥料","Fertilizer",10),("魚餌","Bait",7),("釣魚浮標","Fishing Tackle",10),("大型製作物／設備","Big Craftable",182),
("書籍","Book",20),("技能書","Skill Book",6),("裝飾","Decor",14),("垃圾","Trash",8),("雜物／漂流物","Litter",93),("其他","Other",190),
("皮埃爾販售品","Sell at Pierre's",2),("皮埃爾與瑪妮販售品","Sell at Pierre's and Marnie's",3)
]
festivals = [
("彩蛋節","春季 13 日","上午 9:00–下午 2:00","鵜鶘鎮","尋找彩蛋比賽；攤位販售季節商品與草莓種子。","單人模式需在 50 秒內找到至少 9 顆彩蛋獲勝。"),
("沙漠節","春季 15–17 日","上午 10:00–凌晨 2:00","卡利科沙漠","1.6 新增三日活動，有商店、挑戰、賽跑與每日服務。","先修復巴士；活動期間時間會流逝。"),
("花舞節","春季 24 日","上午 9:00–下午 2:00","煤礦森林","與居民跳舞並購買季節商品。","邀請可交往角色需至少 4 顆心。"),
("夏威夷宴會","夏季 11 日","上午 9:00–下午 2:00","沙灘","將食材放入大鍋，由州長品嚐。","食材種類與品質影響評價及全鎮友誼。"),
("鱒魚大賽","夏季 20–21 日","上午 6:10–凌晨 2:00","煤礦森林河流","1.6 新增釣魚競賽，釣虹鱒取得金色標籤換獎勵。","準備魚竿與魚餌；活動期間時間會流逝。"),
("月光水母起舞","夏季 28 日","晚上 10:00–凌晨 12:00","沙灘","村民聚集海邊觀賞水母遷徙。","觀賞型活動，記得在指定時間前往。"),
("星露谷展覽會","秋季 16 日","上午 9:00–下午 3:00","鵜鶘鎮","展示物品參加評分，玩小遊戲賺星星代幣。","展示多種類、高品質物品以取得高分。"),
("萬靈節","秋季 27 日","晚上 10:00–晚上 11:50","鵜鶘鎮","探索迷宮並購買節日商品。","迷宮內有隱藏路線與金南瓜。"),
("冰雪節","冬季 8 日","上午 9:00–下午 2:00","煤礦森林","參加冰釣比賽與冬季活動。","首次贏得冰釣比賽可獲得特殊漁具獎勵。"),
("魷魚節","冬季 12–13 日","上午 6:10–凌晨 2:00","沙灘","1.6 新增魷魚釣魚競賽，捕獲魷魚取得獎勵。","準備魚竿、魚餌；活動期間時間會流逝。"),
("夜市","冬季 15–17 日","下午 5:00–凌晨 2:00","沙灘","特殊商店、美人魚表演、深海潛水艇釣魚。","可搭潛水艇釣特殊深海魚；留意美人魚表演提示。"),
("冬日星盛宴","冬季 25 日","上午 9:00–下午 2:00","鵜鶘鎮","與神祕朋友交換禮物。","冬季 18 日會收到信件，告知你的送禮對象。"),
]

data = {
    "villagers":[{"name":n,"en":e,"birthday":b,"home":h,"loved":l,"portrait":"https://cdn.source.gs/stardew-valley/img/"+img,"url":url} for n,e,b,h,l,img,url in villagers],
    "items":[{"name":n,"cat":c,"emoji":em,"season":s,"where":w,"use":u,"slug":slug,"url":"https://stardew.gs/items/"+slug+"/"} for n,c,em,s,w,u,slug in items],
    "categories":[{"zh":zh,"en":en,"count":count} for zh,en,count in categories],
    "festivals":[{"name":n,"date":d,"time":t,"place":p,"desc":desc,"tips":tips} for n,d,t,p,desc,tips in festivals]
}

html = r'''<!DOCTYPE html>
<html lang="zh-Hant"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>星露谷物語｜像素百科</title>
<style>
:root{--ink:#47392e;--green:#4d754a;--green2:#e4efd9;--cream:#fff9eb;--paper:#f2e5c9;--line:#bba47a;--gold:#d9b15c;--pink:#f2d6d2}
*{box-sizing:border-box}body{margin:0;background:#dce8d1;color:var(--ink);font-family:system-ui,-apple-system,"Noto Sans TC",sans-serif}
header{background:#416744;color:#fff6dc;text-align:center;padding:20px 12px 16px;border-bottom:6px solid #2d4c34}
h1{font-size:clamp(24px,5vw,36px);margin:0;letter-spacing:2px;text-shadow:3px 3px #29462f}
header p{margin:7px 0 0;font-size:13px;color:#e4efcf}
main{max-width:1080px;margin:auto;padding:16px}
.panel{background:var(--cream);border:3px solid var(--ink);border-radius:8px;box-shadow:5px 5px 0 #a7b995;padding:16px;margin-bottom:15px}
.homeHero{text-align:center;padding:20px 10px;background:linear-gradient(#fff9eb,#f5e9cc)}
.homeHero .farm{font-size:46px;line-height:1.4}.homeHero h2{font-size:22px;margin:6px 0}.homeHero p{margin:5px 0;color:#74634d}
.homeGrid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.big{border:2px solid var(--ink);background:#f4dfaa;color:var(--ink);border-radius:7px;padding:18px 8px;font-weight:900;font-size:17px;cursor:pointer;box-shadow:3px 3px 0 #b99b60}
.big span{display:block;font-size:32px;margin-bottom:7px}
button{font:inherit;cursor:pointer}button:hover{filter:brightness(1.04);transform:translateY(-1px)}button:active{transform:translate(2px,2px);box-shadow:none}
.toolbar{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin:12px 0}
input,select{font:inherit;padding:10px;border:2px solid var(--line);border-radius:5px;background:#fff;color:var(--ink)}
input{flex:1;min-width:160px}.btn{border:2px solid var(--ink);border-radius:5px;padding:9px 12px;background:#dce9d1;color:var(--ink);font-weight:800;box-shadow:2px 2px 0 #9aab89}
.btn.gold{background:#f3dfae}.btn.pink{background:#f4deda}
h2{margin:0 0 12px;font-size:21px}.sub{color:#796c5a;font-size:13px;line-height:1.6}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:10px}
.card{background:#fffdf5;border:2px solid var(--line);border-radius:7px;padding:10px;text-align:center;cursor:pointer;min-height:128px}
.card:hover{border-color:var(--green);background:#f1f7e9}
.portrait{height:76px;width:76px;object-fit:contain;image-rendering:pixelated;background:#e6eddb;border:2px solid #9fb28a;border-radius:5px;margin:0 auto 7px;display:block}
.itemEmoji{font-size:38px;height:76px;display:grid;place-items:center}
.card strong{display:block;font-size:14px}.chip{display:inline-block;background:#e8efdF;border:1px solid #b5c6a4;border-radius:4px;padding:2px 7px;font-size:11px;margin:3px}
.hidden{display:none!important}.back{margin-bottom:12px}
.detailTop{display:flex;gap:16px;align-items:center;flex-wrap:wrap}
.detailPortrait{width:112px;height:112px;object-fit:contain;image-rendering:pixelated;background:#e5edda;border:3px solid var(--ink);border-radius:6px}
.detail h3{font-size:16px;color:#4d754a;margin:16px 0 5px}.detail p{line-height:1.75;margin:5px 0}
.pills{display:flex;flex-wrap:wrap;gap:5px}.pill{background:#f1e5c9;border:1px solid #c7b28b;border-radius:4px;padding:4px 8px;font-size:13px}
.note{background:#fff1c9;border-left:4px solid #d0a33f;padding:10px 12px;margin-top:13px;font-size:13px;line-height:1.65}
.categoryGrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:9px}
.cat{border:2px solid var(--line);background:#fffdf5;border-radius:6px;padding:12px;text-align:left;cursor:pointer;color:var(--ink)}
.cat b{display:block}.cat small{color:#756956}
.tabs{display:flex;gap:7px;flex-wrap:wrap}.tabs button{border:1px solid var(--line);background:#fff3d8;border-radius:5px;padding:7px 10px}
footer{text-align:center;color:#65765c;font-size:12px;padding:10px 8px 28px}
a{color:#386b4a;font-weight:700}
@media(max-width:560px){main{padding:10px}.panel{padding:12px}.homeGrid{grid-template-columns:1fr}.big{display:flex;align-items:center;justify-content:center;gap:12px;padding:12px}.big span{margin:0}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.categoryGrid{grid-template-columns:repeat(2,minmax(0,1fr))}.detailPortrait{width:88px;height:88px}}
</style></head><body>
<header><h1>✦ 星露谷物語 ✦</h1><p>STARDEW VALLEY · 像素風隨身百科</p></header>
<main>
<section id="home" class="panel homeHero">
<div class="farm">🌻 🐓 🌱</div><h2>今天想查些什麼？</h2><p>農場生活的小幫手，想找的攻略都在這裡。</p>
<div class="homeGrid">
<button class="big" onclick="section('villagers')"><span>🧑‍🌾</span>A. 居民資訊</button>
<button class="big" onclick="section('items')"><span>🎒</span>B. 物品資訊</button>
<button class="big" onclick="section('festivals')"><span>🎪</span>C. 節日資訊</button>
</div>
<div class="note">資料基準：原版 1.6.15。居民與物品的完整遊戲資料量很大；本百科提供繁中快速查詢，並連結至依遊戲資料檔建立的完整資料庫，方便核對完整喜好、行程、來源與用途。</div>
</section>

<section id="listing" class="panel hidden">
<button class="btn back" onclick="home()">← 回首頁</button>
<h2 id="listTitle"></h2>
<div class="toolbar"><input id="search" placeholder="輸入名稱搜尋…" oninput="render()"><select id="filter" onchange="render()"></select></div>
<div id="extraTools" class="toolbar hidden"></div>
<div id="cards" class="grid"></div>
<div id="categoryList" class="categoryGrid hidden"></div>
<div id="external" class="note hidden"></div>
</section>

<section id="detail" class="panel hidden">
<button class="btn back" onclick="back()">← 返回列表</button>
<div id="detailContent" class="detail"></div>
</section>
</main>
<footer>星露谷像素百科 · 粉絲自製查詢工具，非官方產品<br>
<a href="https://stardew.gs/about/" target="_blank" rel="noopener">資料來源與版本說明</a> ·
<a href="https://stardewvalleywiki.com/" target="_blank" rel="noopener">Stardew Valley Wiki</a></footer>
<script>
const DATA=__DATA__;
let current="villagers",last="villagers",subCategory=null;
const $=id=>document.getElementById(id);
function section(s){current=s;last=s;subCategory=null;$("home").classList.add("hidden");$("detail").classList.add("hidden");$("listing").classList.remove("hidden");$("search").value="";$("cards").classList.remove("hidden");$("categoryList").classList.add("hidden");$("extraTools").classList.toggle("hidden",s!=="villagers");$("external").classList.toggle("hidden",s!=="items");
$("listTitle").textContent={villagers:"🧑‍🌾 居民圖鑑",items:"🎒 物品圖鑑",festivals:"🎪 節日年曆"}[s];
let opts=s==="villagers"?["全部居民","可交往居民","不可交往居民","春季生日","夏季生日","秋季生日","冬季生日"]:s==="items"?["全部季節","春季","夏季","秋季","冬季","全年"]:["全部季節","春季","夏季","秋季","冬季"];
$("filter").innerHTML=opts.map(x=>`<option>${x}</option>`).join("");
if(s==="items"){showCategories();$("external").innerHTML='完整物品資料庫依遊戲檔案整理，收錄 <b>989 件物品</b>、分類、售價、來源、用途、配方與居民送禮關聯。<br><a href="https://stardew.gs/items/" target="_blank" rel="noopener">開啟完整物品資料庫 ↗</a>（英文資料，可用瀏覽器翻譯）';}
if(s==="villagers")$("extraTools").innerHTML='<button class="btn gold" onclick="giftFinder()">🎁 用物品反查居民最愛</button><span class="sub">完整五級喜好與逐時行程可從人物詳細頁開啟。</span>';
render();}
function showCategories(){$("cards").classList.add("hidden");$("categoryList").classList.remove("hidden");$("categoryList").innerHTML=DATA.categories.map(c=>`<button class="cat" onclick="openCategory('${c.en}')"><b>${c.zh}</b><small>${c.count} 項 · ${c.en}</small></button>`).join("");}
function openCategory(cat){subCategory=cat;$("cards").classList.remove("hidden");$("categoryList").classList.add("hidden");$("filter").value="全部季節";$("search").value="";$("listTitle").textContent="🎒 "+(DATA.categories.find(c=>c.en===cat)?.zh||cat);$("external").innerHTML=`這個分類在完整資料庫中有對應的全部條目。<a href="https://stardew.gs/items/" target="_blank" rel="noopener">開啟「${cat}」完整清單 ↗</a>`;render();}
function render(){let q=$("search").value.trim().toLowerCase(),f=$("filter").value;let arr=[];
if(current==="villagers"){arr=DATA.villagers.filter(v=>(!q||(v.name+v.en+v.birthday+v.home).toLowerCase().includes(q))&&(f==="全部居民"||(f==="可交往居民"?["Abigail","Alex","Elliott","Emily","Haley","Harvey","Leah","Maru","Penny","Sam","Sebastian","Shane"].includes(v.en):f==="不可交往居民"?!["Abigail","Alex","Elliott","Emily","Haley","Harvey","Leah","Maru","Penny","Sam","Sebastian","Shane"].includes(v.en):v.birthday.startsWith(f.replace("生日","")))));$("cards").innerHTML=arr.map((v,i)=>`<div class="card" onclick="showVillager('${v.en}')"><img class="portrait" src="${v.portrait}" alt="${v.name}" loading="lazy"><strong>${v.name}</strong><span class="chip">${v.birthday}</span></div>`).join("")||"找不到資料";}
else if(current==="items"){arr=DATA.items.filter(v=>(!subCategory||subCategory==="全部"||v.cat===subCategory)&&(!q||(v.name+v.cat+v.season+v.where+v.use).toLowerCase().includes(q))&&(f==="全部季節"||f==="全年"||v.season.includes(f)));$("cards").innerHTML=arr.map((v,i)=>`<div class="card" onclick="showItem('${v.slug}')"><div class="itemEmoji">${v.emoji}</div><strong>${v.name}</strong><span class="chip">${v.cat}</span><span class="chip">${v.season}</span></div>`).join("")||"本地快速清單沒有符合項目；可使用上方完整資料庫。";}
else{arr=DATA.festivals.filter(v=>(!q||(v.name+v.date+v.place+v.desc).toLowerCase().includes(q))&&(f==="全部季節"||v.date.includes(f)));$("cards").innerHTML=arr.map((v,i)=>`<div class="card" onclick="showFestival('${v.name}')"><div class="itemEmoji">🎉</div><strong>${v.name}</strong><span class="chip">${v.date}</span><span class="chip">${v.place}</span></div>`).join("")||"找不到資料";}}
function showVillager(en){let v=DATA.villagers.find(x=>x.en===en);$("detailContent").innerHTML=`<div class="detailTop"><img class="detailPortrait" src="${v.portrait}" alt="${v.name}"><div><h2>${v.name} <small>(${v.en})</small></h2><span class="pill">生日：${v.birthday}</span><span class="pill">住址：${v.home}</span></div></div><h3>最愛禮物（快速摘要）💖</h3><p>${v.loved.split("、").map(x=>`<span class="pill">${x}</span>`).join("")}</p><h3>完整五級禮物喜好</h3><p>包含最愛、喜歡、普通、不喜歡、討厭，以及通用禮物規則與個人例外。</p><h3>每日行程與特殊行程 🕒</h3><p>完整資料包含季節、星期、雨天、節日、婚後等情境，以及每個時間點的移動地點。</p><h3>人物完整資料</h3><p>生日、居住地、人物關係、好感事件、電影喜好與行程表。</p><div class="toolbar"><a class="btn gold" href="${v.url}" target="_blank" rel="noopener">查看 ${v.name} 完整資料與行程 ↗</a></div><div class="note">本頁先提供繁中快速資訊。完整五級喜好與逐時路線以連結資料庫所讀取的遊戲原始資料為準；居民行程會依季節、星期、天氣、事件及婚後狀態改變。</div>`;openDetail();}
function showItem(slug){let v=DATA.items.find(x=>x.slug===slug);$("detailContent").innerHTML=`<div class="detailTop"><div style="font-size:72px">${v.emoji}</div><div><h2>${v.name}</h2><span class="pill">${v.cat}</span><span class="pill">${v.season}</span></div></div><h3>如何取得</h3><p>${v.where}</p><h3>用途</h3><p>${v.use}</p><h3>完整物品資料</h3><p>可進一步查看售價、品質、取得來源、配方、收集包、機器加工、居民喜好與相關用途。</p><div class="toolbar"><a class="btn gold" href="${v.url}" target="_blank" rel="noopener">查看完整物品資料 ↗</a></div><div class="note">若要查詢此物品在全部居民中的喜好，請在完整資料頁查看 Gift／送禮關聯。分類完整清單也可從物品圖鑑首頁進入。</div>`;openDetail();}
function showFestival(name){let v=DATA.festivals.find(x=>x.name===name);$("detailContent").innerHTML=`<h2>🎪 ${v.name}</h2><div class="pills"><span class="pill">${v.date}</span><span class="pill">${v.time}</span><span class="pill">${v.place}</span></div><h3>活動內容</h3><p>${v.desc}</p><h3>攻略與提醒</h3><p>${v.tips}</p><div class="note">節慶期間部分商店或居民行程會改變；部分活動時間會正常流逝。節日資料依原版 1.6。</div>`;openDetail();}
function openDetail(){$("listing").classList.add("hidden");$("detail").classList.remove("hidden");}
function back(){$("detail").classList.add("hidden");$("listing").classList.remove("hidden");}
function home(){$("listing").classList.add("hidden");$("detail").classList.add("hidden");$("home").classList.remove("hidden");}
function giftFinder(){let q=prompt("輸入物品名稱（例如：南瓜、紫水晶、鑽石）");if(!q)return;let found=DATA.villagers.filter(v=>v.loved.toLowerCase().includes(q.trim().toLowerCase()));$("detailContent").innerHTML=`<h2>🎁 ${q}｜居民最愛禮物查詢</h2>${found.length?`<p>快速清單中列為最愛的居民：</p><div class="pills">${found.map(v=>`<span class="pill">${v.name}</span>`).join("")}</div>`:"<p>快速清單沒有找到相符項目；這不代表其他居民不喜歡此物品。</p>"}<div class="note">這個快速反查只比對本站列出的居民最愛摘要，並非完整送禮資料。完整的個人例外、通用喜好與五級分類請查閱<a href="https://stardew.gs/villagers/" target="_blank" rel="noopener">完整居民資料庫</a>。</div>`;openDetail();}
</script></body></html>'''
html = html.replace("__DATA__", json.dumps(data, ensure_ascii=False, separators=(",",":")))
out=Path("/mnt/data/stardew_valley_pixel_encyclopedia.html")
out.write_text(html,encoding="utf-8")
print(f"Created {out} ({out.stat().st_size:,} bytes); residents={len(villagers)}, local_items={len(items)}, item_categories={len(categories)}, festivals={len(festivals)}")
