<div align="center">

# 📐 CADmo

**CAD at drafting app para sa Windows at Mac, mula sa Student Web Solutions.**<br>
Iguhit ang plano ng bahay mo: pader, kuwarto, pinto, sukat at layers. Nagbubukas at nagse-save ng **DWG** at **DXF**.

[![I-download para sa Windows](https://img.shields.io/badge/I--download-Windows-0E7F47?style=for-the-badge)](../../releases/latest)
&nbsp;
[![I-download para sa Mac](https://img.shields.io/badge/I--download-Mac-14181F?style=for-the-badge&logo=apple&logoColor=white)](../../releases/latest)

![Version 1.0.0](https://img.shields.io/badge/version-1.0.0-14181F?style=for-the-badge)
![Free trial na 24 oras](https://img.shields.io/badge/FREE%20TRIAL-24%20oras-F5B400?style=for-the-badge)
![₱999, isang bayad lang](https://img.shields.io/badge/%E2%82%B1999-isang%20bayad%20lang-0E7F47?style=for-the-badge)

[Download](#download) · [Pag-install](#pag-install) · [Mga feature](#mga-feature) · [Unang drawing](#unang-drawing) · [Trial at FULL](#trial-at-full) · [Mga tanong](#mga-tanong)

</div>

---

## Bakit CADmo?

- 💸 **Isang bayad lang.** ₱999, habang-buhay sa isang computer, kasama ang lahat ng future update. Walang subscription.
- 🆓 **Subukan muna.** 24 oras na free trial bago ka magbayad.
- ⌨️ **Command line at shortcut.** I-type ang `L` para sa linya, `O` sa offset, `TR` sa trim.
- 📂 **DWG at DXF.** Buksan ang drawing na galing sa iba, at i-save para mabuksan din nila.
- 📴 **Gumagana kahit walang internet.** Kailangan lang ng internet sa pagsisimula ng trial at sa pag-activate.
- 🔒 **Nasa computer mo ang drawing mo.** Device ID, key, at version ng app at system lang ang ipinapadala para sa license. Hindi kasama ang pangalan mo, ang drawing, o ang pangalan ng file.

## Download

Kunin ang pinakabago sa **[Releases](../../releases/latest)**.

| Computer mo | File | Kailangan |
|---|---|---|
| 🪟 **Windows** | `CADmo-Setup-1.0.0-x64.exe` | Windows 10 o 11, 64-bit |
| 🍎 **Mac** | `cadmo-1.0.0-macos-aarch64.dmg` | Apple Silicon (M1 o mas bago), macOS 11 pataas |

> [!IMPORTANT]
> **Hindi gagana sa Intel Mac** ang version na ito. Para malaman kung ano ang sa iyo: i-click ang logo ng Apple sa itaas na kaliwa → **About This Mac**. Dapat **Apple M1, M2, M3** o mas bago ang nakasulat sa Chip.

> [!WARNING]
> **Dito lang mag-download**, o sa link na galing sa [Facebook page ng Student Web Solutions](https://www.facebook.com/studentwebsolutions/). Huwag mag-install ng CADmo na ipinasa sa group chat o galing sa ibang site.

## Pag-install

### 🪟 Windows

1. I-download ang `CADmo-Setup-1.0.0-x64.exe` at i-double-click.
2. Kapag lumabas ang **"Windows protected your PC"**, i-click ang **More info → Run anyway**.
3. Tapusin ang installer, tapos buksan ang **CADmo** sa Start menu.

### 🍎 Mac

1. I-download ang `cadmo-1.0.0-macos-aarch64.dmg` at buksan.
2. I-drag ang **CADmo** papunta sa **Applications**.
3. Buksan ang CADmo. Kapag hinarang ng Mac, pumunta sa **System Settings → Privacy & Security**, mag-scroll pababa, at i-click ang **Open Anyway**. Sa mas lumang macOS, puwede ring **right-click → Open**.

Sa unang bukas lang ito kailangan.

> **Bakit may babala?** Wala pang bayad na certificate ang app mula sa Microsoft at Apple, kaya hindi pa nila kilala ang gumawa. Para makasiguro, ikumpara ang **SHA-256** ng file mo sa nakalagay sa tabi nito sa Releases.

## Mga feature

| | Kaya nitong gawin |
|---|---|
| ✏️ **Pagguhit** | Line, polyline, rectangle, circle, arc, ellipse, polygon, spline, text |
| 🛠️ **Pag-edit** | Move, copy, rotate, scale, mirror, stretch, offset, trim, extend, fillet, chamfer, array |
| 🎯 **Eksaktong puwesto** | Object snaps, ortho, polar tracking, grid, at pag-type ng eksaktong sukat |
| 📏 **Sukat at notes** | Dimensions, leaders, tables, at text gamit ang fonts ng computer mo |
| 🗂️ **Layers** | Sariling kulay, linetype at lineweight; puwedeng itago, i-freeze o i-lock |
| 🧱 **Hatch at blocks** | Pattern, solid at gradient na fill; mga block na paulit-ulit mong magagamit |
| 📄 **Layouts** | Paper space, viewports at page setup |
| 📂 **Files** | Buksan at i-save ang DWG at DXF |
| 🖨️ **Print at PDF** | Print, plot at PDF export (**CADmo FULL**) |

## Unang drawing

Subukan natin ang isang bahay na **6 × 8 metro**. Sa **Home** screen, piliin ang **New (metric)**. Milimetro ang sukat dito, kaya `6000` ang 6 metro.

I-type ang nasa kahon, tapos pindutin ang **Enter** sa bawat linya.

**1. Iguhit ang labas ng bahay**

```text
REC
0,0
@6000,8000
```

**2. Ilapit ang view para makita nang buo**

```text
ZOOM
E
```

**3. Gawing makapal ang pader (15 cm)**

```text
O
150
```

I-click ang rectangle, mag-click sa loob nito, tapos pindutin ang **Enter** para matapos.

**4. Palakihin ang text ng sukat**

```text
DIMSCALE
50
```

Gawin ito bago maglagay ng sukat. Kung hindi, napakaliit ng mga numero sa ganito kalaking plano.

**5. Ituloy mo na**

| Gusto mong gawin | I-type |
|---|---|
| Hatiin ang mga kuwarto | `L` |
| Putulin ang sobra, gaya ng sa pinto | `TR` |
| Pahabain hanggang sa pader | `EX` |
| Lagyan ng sukat | `DLI` |
| Ayusin ang layers | `LA` |
| Kopyahin / ilipat | `CO` / `M` |
| Punuin ng pattern | `H` |
| Bumalik ng isang hakbang | `U` |

Mayroon ding mga sample drawing sa **Home** screen na puwede mong buksan at pag-aralan.

> [!NOTE]
> Pang-guhit ang CADmo. Bago magpatayo, ipa-check ang plano sa **licensed na architect o civil engineer**.

## Trial at FULL

| | Free trial | CADmo FULL |
|---|:---:|:---:|
| **Presyo** | Libre | **₱999, isang bayad** |
| **Tagal** | 24 oras | Habang-buhay, sa isang computer |
| Gumuhit at mag-edit | ✅ | ✅ |
| Buksan at i-save ang DWG at DXF | ✅ | ✅ |
| Print, plot at PDF export | ❌ | ✅ |
| Export sa ibang format at PDF import | ❌ | ✅ |
| Data extraction, scripts at LISP | ❌ | ✅ |
| Updates | ✅ | ✅ Habang-buhay |

### Paano simulan ang trial

Buksan ang CADmo at i-click ang **Start the 24-hour FREE TRIAL**. Doon magsisimula ang 24 oras, kaya pindutin mo kapag handa ka nang sumubok.

### Paano kumuha ng CADmo FULL

1. Sa CADmo, i-click ang **How to avail**.
2. Bayaran ang **₱999** gamit ang GCash na nakalagay **sa loob ng app**.
3. I-send ang screenshot ng bayad at ang **Device ID** mo sa [Student Web Solutions](https://www.facebook.com/studentwebsolutions/).
4. Kapag na-check na ang bayad, ipapadala sa parehong chat ang **16-digit na key** mo.
5. Ilagay ang key sa CADmo. Tapos na!

Sa Student Web Solutions lang galing ang key. Kung may ibang nag-aalok nito sa iyo, huwag magbayad.

## Mga tanong

<details>
<summary><b>Mawawala ba ang drawing ko kapag natapos ang trial?</b></summary>
<br>
Hindi. Mabubuksan at mase-save mo pa rin ang mga drawing mo. Kailangan ng FULL para makapagguhit at makapag-edit ulit.
</details>

<details>
<summary><b>Puwede ba ang isang key sa dalawang computer?</b></summary>
<br>
Hindi. Para sa isang computer lang ang bawat key, dahil ginawa ito para sa Device ID niyon.
</details>

<details>
<summary><b>Kailangan ko bang magbayad ulit kapag in-uninstall ko ang app?</b></summary>
<br>
Hindi, basta sa parehong computer mo ito ibinalik. Itago lang ang 16-digit na key mo.
</details>

<details>
<summary><b>Mauulit ba ang trial kapag nag-reinstall ako?</b></summary>
<br>
Hindi. Nakatali ang trial sa computer mo, kahit i-uninstall mo ang app. Kapag may bagong version, puwede itong magbukas ng panibagong 24 oras na trial.
</details>

<details>
<summary><b>Mabubuksan ba nito ang lahat ng DWG file?</b></summary>
<br>
Karamihan, pero hindi lahat. Version 1 pa lang ito, at may mga komplikadong bahagi ng drawing na hindi pa nito kaya at maaaring hindi maisama kapag nag-save. <b>Magtabi muna ng kopya ng orihinal</b> bago mag-edit ng mahalagang file.
</details>

<details>
<summary><b>May bug o may gusto akong ipadagdag. Saan ko sasabihin?</b></summary>
<br>
I-message ang <a href="https://www.facebook.com/studentwebsolutions/">Student Web Solutions</a>. Isama ang screenshot, kung Windows o Mac ka, at kung ano ang ginawa mo bago lumabas ang problema.
</details>

## Credits at license

Binuo ang CADmo mula sa **[CADCraft](https://github.com/storytold/cadcraft)**, isang open-source na CAD app. Copyright © 2026 ArtCraft Team and the CADCraft contributors, sa ilalim ng [MIT](https://github.com/storytold/cadcraft/blob/HEAD/LICENSE-MIT) o [Apache 2.0](https://github.com/storytold/cadcraft/blob/HEAD/LICENSE-APACHE) license.

Hiwalay na proyekto ang CADmo. Hindi ito gawa, sponsored o endorsed ng ArtCraft Team.

Gumagamit din ito ng [acadrust](https://github.com/storytold/acadrust/tree/468b9d8e317755209020d5d3f2f1c8a76210c47f) (MPL 2.0) para sa DWG, na may code mula sa [ACadSharp](https://github.com/DomCR/ACadSharp) (MIT, © 2021 Albert Domenech). Kasama sa app ang buong listahan ng mga license.

---

<div align="center">

**CADmo 1.0.0** · © 2026 Student Web Solutions<br>
[Facebook](https://www.facebook.com/studentwebsolutions/) · [Pinakabagong release](../../releases/latest)

</div>
