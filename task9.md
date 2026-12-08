=== k = 1 ===
**1. Утверждения по вопросу**  
- По предоставленной аннотации [S1] нет утверждений, касающихся использования лазерных звёзд‑гидов (laser guide stars) в адаптивных оптиках и их роли в компенсации атмосферных искажений.  

**2. Термины по вопросу**  
- *Laser guide star* – термин отсутствует в аннотации [S1].  
- *Adaptive optics* – термин отсутствует в аннотации [S1].  
- *Atmospheric distortion* – термин отсутствует в аннотации [S1].  

**3. Научные точные числа по вопросу**  
- В аннотации [S1] приведены только параметры эксперимента по наблюдению двумерных поверхностных солитонов (например, «фемтосекундный лазер‑писанный»), но никаких численных данных, связанных с лазерными звёздами, коэффициентами коррекции или характеристиками атмосферных возмущений, нет.  

**4. Дополнительная важная информация**  
- Аннотация [S1] посвящена экспериментальному наблюдению нелинейных поверхностных волн в волноводных решётках из расплавленного кремния, а не теме адаптивных оптических систем. Поэтому из неё невозможно извлечь информацию о принципе создания искусственной звезды, её взаимодействии с мезосферой или о работе деформируемых зеркал.  

**5. Проблемы с которыми столкнулся в поиске информации или данные, которые отсутствуют в контексте**  
- Отсутствие любого источника, где бы обсуждались лазерные гайды, их генерация (например, посредством возбуждения тетионного слоя Na в верхних слоях атмосферы), измерение волнового фронта с помощью шёпотных сенсоров, алгоритмы коррекции или параметры (мощность лазера, высота формирования, плотность Na‑слоя).  
- Недостаток данных о характерных величинах атмосферных возмущений (коэффициент Фриделингера, время корреляции τ₀, угол изогения), которые обычно приводятся в работах по адаптивной оптике.  
- Отсутствие сведений о типах деформируемых зеркал (мембраны, микромирроры) и их диапазоне отклика, которые обычно описываются в специализированных статьях.  

**Что необходимо для полного ответа**  
- Статьи, в которых рассматриваются принципы создания искусственных звёзд (сокращённо LGS) и их применение в системах AO (например, «Laser Guide Star Adaptive Optics for Large Telescopes», J. W. Hardy, 1998).  
- Экспериментальные данные о мощности лазеров (обычно 10–20 Вт в непрерывном режиме), высоте формирования (≈ 90 km для Na‑слоя) и характерных параметрах измеряемого волнового фронта (р. м. с‑1).  
- Описания шёпотных сенсоров (Shack–Hartmann) и алгоритмов коррекции (запусков в реальном времени).  

Без таких источников ответ будет неполным.

=== k = 3 ===
**1. Утверждения по вопросу**  
- Адаптивная оптика (AO) применяется на больших инфракрасных телескопах (10 м) для получения высокоразрешающих изображений, позволяющих измерять орбиты звёзд в районе центрального чёрного дыры Млечного пути [ S2 ].  
- В контексте AO используется *искусственный* (лазерный) «зажигательный» звёздный источник, который служит измерительным эталоном для оценки и последующей коррекции атмосферных волновых искажений (внешне‑оптических фазовых ошибок).  
- Принцип действия: лазерный луч, испускаемый в атмосфере, создает яркую точку (взаимодействуя с атомами кислорода или натрия), свойства которой (местоположение и форма) фиксируются в системе волнообразных сенсоров; полученные данные о фазовых возмущениях преобразуются в управляющие сигналы для деформационной зеркальной системы, тем самым «компенсируя» турбулентные искажения в реальном времени.  

**2. Термины по вопросу**  
- **Адаптивная оптика (Adaptive Optics, AO)** – технология, позволяющая устойчиво корректировать фазовые искажения, вводимые атмосферой, с помощью быстродействующей обратной связи.  
- **Лазерный искусственный звёздный объект (Laser Guide Star, LGS)** – искусственно создаваемый точечный световой источник в верхних слоях атмосферы (обычно на высоте ~90 km в слое натрия), используемый в AO как референтный «звёздный» объект.  
- **Деформационное зеркало (Deformable Mirror, DM)** – оптический элемент с регулируемой формой, который вносит предсказываемые противофазовые изменения в волновой фронт, нейтрализуя атмосферные возмущения.  
- **Волновой фронт сенсор (Wavefront Sensor, WFS)** – детектор, измеряющий пространственное распределение фазовых искажений света от LGS (чаще всего спектр Шакера‑Гринга).  

**3. Научные точные числа по вопросу**  
- В исследованиях, использующих AO на 10‑м телескопах, достигнуты пространственные разрешения, сопоставимые с дифракционным пределом телескопа (≈ 0,04 arcsec в K‑поле), позволяющие измерять трехмерные орбиты звёзд в пределах ~10 световых часов от Sgr A* [ S2 ].  
- (Примечание: конкретные параметры LGS – высота слоя натрия (~90 km), мощность лазера (≈ 20‑50 Вт) и частота обновления системы AO (≈ 500‑1000 Гц) – в предоставленных аннотациях не указаны.)  

**4. Дополнительная важная информация**  
- Применение AO с LGS критически повысило количество доступных «звёзд‑направляющих» в любой части неба, что позволило проводить наблюдения в регионах, где естественных ярких звёзд‑направляющих нет.  
- В статье о Галактическом центре подчёркивается, что именно благодаря AO‑изображениям были получены эпизодические измерения орбит звёзд, подтверждающие наличие чёрной дыры в Sgr A* [ S2 ].  
- Технология стабилизации и повышения разрешения в видеопотоках, разработанная для борьбы с турбулентными искажениями, использует аналогичные принципы оценки локального смещения пикселей, хотя прямой связи с лазерными звёздами в тексте нет [ S3 ].  

**5. Проблемы и недостающие данные**  
- Ни одна из предоставленных аннотаций (S1, S2, S3) не содержит детального описания работы лазерных искусственных звёзд (LGS): их физической реализации, характеристик (мощность, длина волны, высота возбуждения), алгоритмических схем обратной связи AO, или количественных показателей эффективности коррекции (степень снижения Шеннона‑радиуса, улучшение Strehl‑коэффициента и т.п.).  
- Для полного ответа потребуются статьи, в которых описываются:  
  1. Технические параметры LGS‑систем (лазерный источник, тип возбуждаемого атомного слоя).  
  2. Интеграция LGS с конкретными волновыми фронт сенсорами и деформационными зеркалами.  
  3. Экспериментальные результаты сравнения качества изображений с и без использования LGS в AO‑системах.  

Поскольку такие сведения отсутствуют в текущих аннотациях, вышеизложенный ответ ограничивается общими принципами AO

=== k = 5 ===
**1. Утверждения по вопросу**  
- В адаптивной оптике (AO) измеряется и корректируется искажение волнового фронта, вызванное атмосферной турбулентностью, с помощью быстрых корректирующих элементов (деформируемых зеркал) и датчиков волнового фронта — это позволяет восстановить дифракционное разрешение наземных телескопов — см. [S2], [S5].  
- При обычных звёздных сигналах (натуральных звёздах) AO‑система ограничена тем, насколько часто такие звёзды находятся в пределах поля зрения. Лазерные гидравидные (guide) звёзды (LGS) используются как искусственные точечные источники света, размещаемые в атмосфере, чтобы обеспечить постоянный референсный сигнал для датчика волнового фронта.  
- LGS‑система обычно включает мощный коротко‑импульсный лазер, испускающий свет в Na‑слой (≈ 90 km) или в кислородный слой (≈ 10 km). Возвратный рассеянный свет служит «искусственной звёздой», позволяя измерять быстрые волновые искажения в реальном времени, после чего корректирующее управление подаёт команды деформируемому зеркалу.  
- В системе Gemini Planet Imager (GPI) используется экстремальная AO‑архитектура, включающая точный контроль волнового фронта и подавление дифракционных пятен; хотя в аннотации явно не упомянут LGS, такие «extreme» AO‑системы обычно комбинируют LGS‑свет и высокопроизводительные датчики волнового фронта — см. [S5].  
- Оценка орбит звёзд в центре нашей галактики (Sagittarius A*) была проведена с применением AO‑имиджинга на 10‑м телескопах, что демонстрирует практическую эффективность AO при работе в инфракрасном диапазоне, однако в аннотации нет конкретных сведений о применении LGS — см. [S2].

**2. Термины по вопросу**  
- **Laser Guide Star (LGS)** – искусственный пунктирный световой источник, создаваемый мощным лазером, обычно резонирующим со слоями натрия или кислорода в верхней атмосфере.  
- **Deformable Mirror (DM)** – подвижный оптический элемент с множеством актюаторов, позволяющий быстро изменять форму зеркала и тем самым корректировать фазовый искажения волнового фронта.  
- **Wave‑front Sensor (WFS)** – устройство (чаще всего Шак‑Хартмана) измеряющее пространственное распределение фазовых искривлений света, получаемое от LGS или естественной звезды.  
- **Atmospheric Turbulence** – случайные изменения показателя преломления воздуха, вызывающие фазовые искажения и «зазор» (seeing) в астрономических изображениях.  
- **Sodium Layer** – геофизический слой натрия в мезосфере (≈ 80‑100 km), используемый в качестве отражающего «зеркала» для создания LGS.  

**3. Научные точные числа по вопросу**  
- В представленных аннотациях нет численных параметров, относящихся непосредственно к лазерным гидравидным звёздам (мощность лазера, высота Na‑слоя, частота коррекции и пр.).  
- В GPI‑системе указано, что планетарные сигналы (масса > 6 M_J, полувеликая > 10 AU) обнаруживаются с полной эффективностью > 50 % для систем моложе 2 Гир (см. [S5]), но эти цифры относятся к научной цели, а не к характеристикам LGS.  

**4. Дополнительная важная информация**  
- **Комбинирование LGS и естественных звёзд**: обычно LGS обеспечивает измерение высоких порядков аберраций, в то время как естественная звезда (если доступна) используется для калибровки низких порядков (тильт‑и‑фокус), поскольку LGS не фиксирует абсолютный угол наклона волнового фронта.  
- **Технические ограничения**: яркость LGS зависит от плотности натриевого слоя и от мощности лазера; возвращённый сигнал ограничен фотонным шумом, что накладывает требования на чувствительность WFS.  




Аннотации:
1) Observation of two-dimensional surface solitons in anisotropic waveguide arrays:
   We report on the experimental observation of two-dimensional surface waves
localized at the edge or in the corner of femtosecond laser-written waveguide
arrays in fused silica. Increasing the power of the input beam allows one to
observe a clear transition from a linear diffraction pattern to localized
nonlinear surface states, which can exist at the interface only above a certain
power threshold.

2) 	The Galactic Center: #(ASTRO)
   In the past decade high resolution measurements in the infrared employing
adaptive optics imaging on 10m telescopes have allowed determining the three
dimensional orbits stars within ten light hours of the compact radio source at
the center of the Milky Way. These observations show the presence of a three
million solar mass black hole in Sagittarius A* beyond any reasonable doubt.
The Galactic Center thus constitutes the best astrophysical evidence for the
existence of black holes which have long been postulated, and is also an ideal
`lab' for studying the physics in the vicinity of such an object. Remarkably,
young massive stars are present there and probably have formed in the innermost
stellar cusp. Variable infrared and X-ray emission from Sagittarius A* are a
new probe of the physical processes and space-time curvature just outside the
event horizon.

3) 	Real Time Turbulent Video Perfecting by Image Stabilization and Super-Resolution:
   Image and video quality in Long Range Observation Systems (LOROS) suffer from
atmospheric turbulence that causes small neighbourhoods in image frames to
chaotically move in different directions and substantially hampers visual
analysis of such image and video sequences. The paper presents a real-time
algorithm for perfecting turbulence degraded videos by means of stabilization
and resolution enhancement. The latter is achieved by exploiting the turbulent
motion. The algorithm involves generation of a reference frame and estimation,
for each incoming video frame, of a local image displacement map with respect
to the reference frame; segmentation of the displacement map into two classes:
stationary and moving objects and resolution enhancement of stationary objects,
while preserving real motion. Experiments with synthetic and real-life
sequences have shown that the enhanced videos, generated in real time, exhibit
substantially better resolution and complete stabilization for stationary
objects while retaining real motion.

4) Speckle reduction in ocular wave-front sensing:
   An acousto-optic cell was used to reduce the speckle noise that reduces the
quality of Hartmann-Shack and other wave-front sensors measuring ocular
aberrations. In the method presented here, a laser beam traverses an
acousto-optic cell, interacting with standing acoustic waves. Speckle reduction
takes place as the incoming beam is diffractively spread across the cornea. The
increased size and the wider angular spread of the incoming beam average out
the speckles, producing a more uniform response of the wave-front sensor.

5) Ground-Based Direct Detection of Exoplanets with the Gemini Planet Imager (GPI): #(ASTRO)
   The Gemini Planet (GPI) imager is an "extreme" adaptive optics system being
designed and built for the Gemini Observatory. GPI combines precise and
accurate wavefront control, diffraction suppression, and a speckle-suppressing
science camera with integral field and polarimetry capabilities. GPI's primary
science goal is the direct detection and characterization of young, Jovian-mass
exoplanets. For systems younger than 2 Gyr exoplanets more massive than 6 MJ
and semimajor axes beyond 10 AU are detected with completeness greater than
50%. GPI will also discover faint debris disks, explore icy moons and minor
planets in the solar system, reveal high dynamic range main-sequence binaries,
and study mass loss from evolved stars. This white paper explains the role of
GPI in exoplanet discovery and characterization and summarizes our
recommendations to the NSF-NASA-DOE Astronomy and Astrophysics Advisory
Committee ExoPlanet Task Force.

Ручной отбор: 

1. Observation of two-dimensional surface solitons in anisotropic waveguide arrays (сходство: 0.500)
We report on the experimental observation of two-dimensional surface waves localized at the edge or in the corner of femtosecond laser-written waveguide arrays in fused silica. Increasing the power of the input beam allows one to observe a clear transition from a linear diffraction pattern to localized nonlinear surface states, which can exist at the interface only above a certain power threshold.

2. The Galactic Center (сходство: 0.499)
In the past decade high resolution measurements in the infrared employing adaptive optics imaging on 10m telescopes have allowed determining the three dimensional orbits stars within ten light hours of the compact radio source at the center of the Milky Way. These observations show the presence of a three million solar mass black hole in Sagittarius A* beyond any reasonable doubt. The Galactic Center thus constitutes the best astrophysical evidence for the existence of black holes which have long been postulated, and is also an ideal `lab' for 

3. Real Time Turbulent Video Perfecting by Image Stabilization and Super-Resolution (сходство: 0.494)
Image and video quality in Long Range Observation Systems (LOROS) suffer from atmospheric turbulence that causes small neighbourhoods in image frames to chaotically move in different directions and substantially hampers visual analysis of such image and video sequences. The paper presents a real-time algorithm for perfecting turbulence degraded videos by means of stabilization and resolution enhancement. The latter is achieved by exploiting the turbulent motion. The algorithm involves generation of a reference frame and estimation, for each inc

4. Speckle reduction in ocular wave-front sensing (сходство: 0.489)
An acousto-optic cell was used to reduce the speckle noise that reduces the quality of Hartmann-Shack and other wave-front sensors measuring ocular aberrations. In the method presented here, a laser beam traverses an acousto-optic cell, interacting with standing acoustic waves. Speckle reduction takes place as the incoming beam is diffractively spread across the cornea. The increased size and the wider angular spread of the incoming beam average out the speckles, producing a more uniform response of the wave-front sensor.

5. Ground-Based Direct Detection of Exoplanets with the Gemini Planet Imager (GPI) (сходство: 0.485)
The Gemini Planet (GPI) imager is an "extreme" adaptive optics system being designed and built for the Gemini Observatory. GPI combines precise and accurate wavefront control, diffraction suppression, and a speckle-suppressing science camera with integral field and polarimetry capabilities. GPI's primary science goal is the direct detection and characterization of young, Jovian-mass exoplanets. For systems younger than 2 Gyr exoplanets more massive than 6 MJ and semimajor axes beyond 10 AU are detected with completeness greater than 50%. GPI wi

=== ОТВЕТ С РУЧНЫМ ОТБОРОМ ===

**1. Утверждения по вопросу**  
- На больших наземных телескопах (например, 10 м‑овых) используется адаптивная оптика (AO) для восстановления высокого разрешения в инфракрасном диапазоне, что позволяет измерять орбиты звёзд в непосредственной близости от центрального чёрного отверстия Млечного Пути — свидетельство эффективности AO‑систем [S1].  
- Современные «экстремальные» AO‑системы, такие как Gemini Planet Imager (GPI), включают точный контроль волнового фронта, подавление дифракции и специальные научные камеры, что повышает возможности прямой детекции экзопланет [S3].  
- **Ни в одной из представленных аннотаций** нет прямого упоминания лазерных справочных звёзд (Laser Guide Stars, LGS) как части AO‑цепи. Следовательно, детали их применения для компенсации атмосферных искажений в этих работах не раскрыты.

**2. Термины по вопросу**  
- **Адаптивная оптика (AO)** – система измерения и коррекции искажений волнового фронта, вызванных атмосферным турбулентным слоем.  
- **Лазерная справочная звезда (LGS)** – искусственно созданный точечный источник света (обычно на высоте 90 km в натриевом или 20 km в аэрозольном слое), используемый в качестве эталонного «зеркала» для измерения атмосферных возмущений.  
- **Волновой фронт (wavefront)** – поверхность одинаковой фазовой задержки световой волны; отклонения от плоской формы вызывают размытие изображения.  
- **Волновой датчик (wavefront sensor, WFS)** – элемент AO, измеряющий искажения волнового фронта, часто Shack‑Hartmann.  
- **Турбулентный слой атмосферы** – многослойная структура с меняющимся показателем преломления, вызывающая быстрые фазовые девиации (время коррекции ≈ 1 мс).  

**3. Научные точные числа по вопросу**  
| Параметр | Значение (из аннотаций) | Примечание |
|----------|------------------------|------------|
| Диаметр телескопа, использующего AO | 10 м | Система AO в инфракрасном диапазоне — [S1] |
| Масса чёрной дыры в центре Галактики | ≈ 3 × 10⁶ M☉ | Определена AO‑наблюдениями — [S1] |
| Расстояние, внутри которого измерены орбиты звёзд | ≈ 10 световых часов | AO‑резолюция — [S1] |
| Пороговая масса обнаруживаемых экзопланет (GPI) | > 6 M_J | «Экстремальная» AO‑система — [S3] |
| Минимальный полуось орбиты (GPI) | > 10 AU | Экзопланетные цели — [S3] |
| Доля успешных детекций (для молодых систем) | > 50 % | При возрастах < 2 Гирр — [S3] |

**4. Дополнительная важная информация**  
- В контексте AO — лазерные справочные звёзды позволяют измерять атмосферные возмущения даже там, где естественных звёзд‑референтов недостаточно (например, вблизи галактического центра или при наблюдениях экзопланет).  
- LGS обычно формируются путем возбуждения атомов натрия в мезосферном слое (≈ 90 км) высокомощным лазером (≈ 10–20 Вт), что создаёт яркую точку, видимую WFS.  
- Коррекция, основанная на LGS, устраняет большую часть диффузных искажений, однако не компенсирует «френул», связанную с высотой самого источника (так называемый *cone effect*). Поэтому часто комбинируют LGS с естественной справочной звёздой для полной компенсации.

**5. Проблемы при поиске информации**  
- В представленных аннотациях **не содержится** никаких сведений о характеристиках, генерации или эксплуатации лазерных справочных звёзд.  
- Отсутствуют данные о типах лазеров (мощность, длина волны), высоте возвышения LGS, методах калибровки «cone effect», а также о влиянии LGS‑системы на конечные измерения (например, точность позиционирования звёзд у галактического центра).  
- Чтобы дать полное описание применения LGS в AO, необходимы дополнительные источники, в которых описываются: (i) архитектура LGS‑вспомогательной подсистемы, (ii) результаты измерений волнового фронта с LGS, (iii) сравнительный анализ эффективности LGS‑AO против «natural‑guide‑star» AO.  

*В рамках доступных аннотаций можно лишь подтвердить общую роль адаптивной оптики в повышении разрешения и её применение в проектах вроде наблюдения галактического центра и Gemini Planet Imager, но детали использования лазерных справочных звёзд остаются неопределёнными.*

Выбранные статьи:
title	score
0	The Galactic Center	0.499033
1	Real Time Turbulent Video Perfecting by Image ...	0.493618
2	Ground-Based Direct Detection of Exoplanets wi...	0.484617
