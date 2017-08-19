How to find best signal strength?

# ToC
> * [Intro](#intro)
> * [Part List](#part-list)
>     * [Return Policies](#return-policies)
> * [Installation](#installation)
> * [Connection Diagram](#connection-diagram)
> * [Antenna Selection Discussion](#antenna-selection-discussion)
> * [Additional Resources](#additional-resources)

# Intro
- First, call cellular provider and ask them to make adjustments to provider better coverage, sometimes they can tweak it.

# Part List

* 1 x $315: MOFI4500-4GXELTE-SIM4_COMBO - cellular modem + wifi router
    * (ordered) https://www.amazon.com/gp/product/B01EY11K40/ref=od_aui_detailpages00?ie=UTF8&psc=1 
    * http://mofinetwork.com/index.php?main_page=product_info&products_id=199
        * car adapter: http://mofinetwork.com/index.php?main_page=product_info&products_id=184
        * includes free sim card adapter kit for small micro or nano sim
        * Read that a gigabit version will be out end of summer 2017

* 2 x $30: Altelix Directional Antenna 50Ohm 698-2700MHz 12 dBi
    * (ordered) https://www.amazon.com/Altelix-Periodic-Directional-698-2700MHz-Connector/dp/B0747T55NP/ref=nav_signin?ie=UTF8&qid=1502766257&sr=8-1-fkmr1&keywords=12+dBi+700mhz+yagi&
    * or for a greater distance you can use the following:
        * [see discussion below](#Antenna-Selection-Discussion)
        * 2 x $80: 698-755 MHz Yagi Antenna 16 dBi
        * https://www.excel-wireless.com/700-mhz-yagi-antenna/698-755-mhz-yagi-antenna-16-dbi

* 2 x $39 or $49: Coaxial LMR400 Cable, connector types: SMA Male to N Male 25ft
    * (ordered) https://www.amazon.com/LMR-400-Times-Microwave-Digital-Connectors/dp/B00H9II93Q/ref=sr_1_1?s=aht&ie=UTF8&qid=1502816014&sr=1-1&keywords=N+Male+to+SMA+Male+cable+lmr400&refinements=p_n_feature_keywords_four_browse-bin%3A7800973011
    * https://www.amazon.com/SMA-Male-Radio-Antenna-Extension/dp/B00QZEQ5EA/ref=sr_1_3?s=electronics&ie=UTF8&qid=1502680353&sr=1-3&keywords=N+Male+to+SMA+Male+cable
    * https://www.excel-wireless.com/n-male-to-sma-male-lmr400-cable-assemblies/n-male-to-sma-male-lmr400-jumper-25-feet

* 2 x $25: Gas Tube Lightning Surge Protector (N-female to N-male bulkhead) (0-3 GHz) (90V)
    * (ordered) https://www.excel-wireless.com/0-3ghz-gas-tube-surge-protectors/gas-tube-lightning-surge-protector
        * Called Excel Wireless and they recommended the 90V rated ones over the 50 Ohm ones b/c they are rated to  blow at around 230V
    * http://www.balticnetworks.com/laird-sp3-bfm-gas-discharge-surge-protector.html

* 1 x $29: 100ft grounding 10 gauge copper-wire to ground both surge protectors (can use less if needed):
    * I would recommend getting everything in position then figure out how much you need and purchase exact amount at a home depot.
    * https://www.amazon.com/WRGND100-Copper-Ground-Wire-Gauge/dp/B008OILG5I/ref=pd_sim_23_8?_encoding=UTF8&pd_rd_i=B008OILG5I&pd_rd_r=BYEB8BRA84AS736WFPZ2&pd_rd_w=EpAVG&pd_rd_wg=PNUMj&psc=1&refRID=BYEB8BRA84AS736WFPZ2

* 1 x $13: 4-6ft grounding copper rod (should include clamp):
    * https://www.amazon.com/Skywalker-Signature-Ground-Rod-4ft/dp/B009OMMRMO/ref=pd_sbs_23_4?_encoding=UTF8&pd_rd_i=B009OMMRMO&pd_rd_r=WWT0AFYV9HAGEBXPBR77&pd_rd_w=eMySS&pd_rd_wg=781KX&psc=1&refRID=WWT0AFYV9HAGEBXPBR77

* 1 x $TBD: Mounting Mast - yagi mast diameter: 1.2 - 2.0 Inches (30-50 mm)
    * Options/Ideas
        * http://www.homedepot.com/p/Everbilt-96-in-x-1-5-16-in-Heavy-Duty-White-Closet-Pole-HD-0015-8WT/205561108

Total: `$542.00`

### Additional Costs
* 1 x - $80/mo: Unlimited Data SIM Card (Verizon)

Total: `$80.00/mo`

### Optional
* 2 x $10 - Alfa 2.4ghz WiFi SMA Antenna (9dBi) - to improve wifi broadcast signal
    * https://www.amazon.com/Alfa-Booster-OMNI-Directional-High-Gain-Adapters/dp/B002MUU6L4/ref=pd_sbs_23_3?_encoding=UTF8&pd_rd_i=B002MUU6L4&pd_rd_r=BA5X0D1D0JGTWGTFJDB8&pd_rd_w=01DU3&pd_rd_wg=HSCZ0&psc=1&refRID=BA5X0D1D0JGTWGTFJDB8

Total: `$20`

### Return Policies
* MOFI: 30 day refund 
* Excel Wireless: 14 day return policy no questions asked

***

# Installation
- It is my understanding that because we are trying to capture Verizon LTE, that a MIMO configuration is best.
[[https://github.com/BatteryAcid/isp-research/blob/master/images/mimo.jpg]]

***

# Connection Diagram
* Yagi//N-female -> N-male//N-female_surge -> N-male//SMA-male__cable -> SMA-female//MOFI

Connector types:

[[https://github.com/BatteryAcid/isp-research/blob/master/images/connectors.jpg]]

***

# Antenna Selection Discussion
* It appears for a closer/hilly area, a lower dBi gain (12-14) would be better.
* Using a higher gain like 16dBi would be better for a greater distance with good line of sight.

Sources:
* https://www.telcoantennas.com.au/site/category/products/home-office/outdoor
* https://www.telcoantennas.com.au/site/what-antenna-do-i-need

***

# Additional Resources
* http://www.ubersignal.com/cell-phone-signal-booster-for-home
* https://www.youtube.com/watch?v=IddB63xWT7A
* https://www.reddit.com/r/HomeNetworking/comments/684u8r/extreme_lte_networking_double_yagi_band_12_video/
* Find towers nearby: http://www.antennasearch.com/sitestart.asp
* Frequencies by Provider: https://www.wilsonamplifiers.com/frequencies-by-provider
* https://commotionwireless.net/docs/build/grounding-lightning-protection/
