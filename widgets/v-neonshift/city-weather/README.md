# City Weather

Requires Omalauncher with Linux, Python, Pillow, curl and bash. Tap the tile, review the data notice, enable updates and allow approximate location. Once ready, select Pixel Metropolis Local in Appearance → Wallpaper → Home. Keep the widget on a page you visit. Omalauncher only polls it while visible, at 15-minute intervals. This is not background tracking. The local clock continues to change the light even offline.

The widget runs embedded, readable Python. It reads approximate coordinates from the launcher and sends a rounded point to Open-Meteo and a bounding box to the OpenStreetMap Overpass API. No downloaded code is executed. Weather codes select clear, fog, snow, sleet or rain effects. Storms use rain. Traffic is decorative and follows mapped road segments. The map refreshes after about 380 metres of reported movement or after 24 hours. Location accuracy and map completeness vary. Network failure leaves the last scene intact.

The widget stores a map center in ~/.cache/pixel-metropolis-v1/center-neon and writes a local wallpaper to ~/.config/omalauncher/widgets/wallpaper-pixel-metropolis-local.owl. Do not share that generated file or its preview. Pausing stops scheduled updates, keeping these files. To remove personal data, pause updates, select a different background and remove those two files. No system settings are changed automatically.

Map data © OpenStreetMap contributors, ODbL 1.0, https://www.openstreetmap.org/copyright
Weather by Open-Meteo, https://open-meteo.com/ (CC BY 4.0). The public endpoint is for non-commercial use subject to https://open-meteo.com/en/terms. Service limits and availability apply. The MIT license covers the original code and artwork only.

## Настройка
Откройте виджет City Weather, включите карту и разрешите примерную геолокацию. Когда карта готова, выберите Pixel Metropolis Local в разделе «Оформление → Обои → Главный экран». Обновление выполняется раз в 15 минут, пока виджет виден. Для карты в Overpass передаются границы района, для погоды в Open-Meteo отправляются округлённые координаты. Пауза сохраняет последний фон. Не публикуйте локальные обои и их снимки.

## Review notes
The shader expression atlas.eval(uv) samples an embedded image in Android Graphics Shading Language. The Python reader processes JSON only. The generated wallpaper uses a fixed local template with rendered images, numeric paths and a weather code selected from a fixed list.

## License

MIT License

Copyright (c) 2026 v-neonshift

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
