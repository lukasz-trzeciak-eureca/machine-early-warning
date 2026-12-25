# Early warning for machines, from the sensors they already have

Condition monitoring and anomaly detection without failure examples.

An ordinary alarm sounds when a reading crosses a limit. If the limit is set wide, the alarm comes when something has already happened. If it is set tight, it sounds so often that people stop listening. Early warning asks a different question: does the machine still work the way it did when it was healthy? The time between that change and a failure is the time to act.

I have a formula and a program that ask this question. The program reads what the sensors of a machine record, and it tells the owner which machine no longer works the way it did when it was healthy, since which day, and which sensors show it.

**They have already given concrete results on sixteen open data sets, although nobody who knows those machines told me when they were healthy. Each time I took weeks near a beginning.**

- **4 days before the customer called.** A heating substation passed on less than half of its usual heat from January 9. The program named that day. The customer reported it on January 13, and a blocked pump was replaced.
- **13 of 35.** Reading one day after another, the program wrote between one and seven days before 13 of the 35 faults that customers reported at the heating substations of one manufacturer; by chance it would have been about five. At those of another it wrote mostly on the day of the report itself.
- **501 days with the wrong meter.** The system of a heating company stored 1,598 megawatt-hours for a building whose own meter had counted 7,385. The program names the day on which it began.
- **37 megawatt-hours that were never produced.** The power column of a wind turbine that stood still adds up to that much.
- **2 of 2.** The two failures in the public record of the MetroPT2 compressor are readings copied into the file from another compressor.
- **0 settings to choose.** The same program went unchanged through compressors, a water pump, wind turbines and heating substations.

A program does all this, so it can watch any number of machines at the same time: for more machines it is enough to run more copies. Ten million readings from one winter of 35 buildings take it less than a minute and a half on one laptop. Under "If you use these data" you will find the files and the days with which you can check the results yourself.

**Full article and results: https://eurecaintelligent.dev/article**

**For machine owners: https://eurecaintelligent.dev/machine-owners**

**For heating companies: https://eurecaintelligent.dev/heating-companies (in German: https://eurecaintelligent.dev/fernwaerme)**

**A water pump that kept failing: https://eurecaintelligent.dev/water-pump**

## First there was a formula

I derived it myself, and the use for it I found later. It compares the readings of a sensor with a time when the machine was healthy, and it returns one number: how far they have moved away from that time.

- As long as things are as usual, that number stays low.
- A single wrong reading hardly moves it. A change that lasts does.
- Pressure, temperature and electric current are all measured on the same scale, so it is possible to count how many sensors have moved away at the same time.
- It needs no examples of failures. A time in which the machine worked well is enough.

This is exactly what early warning needs. That is why I turned to machines, and around the formula I built a program.

## What was behind the named day

I checked that day on public records of heating substations, wind turbines, metro train compressors and a water pump.

- Heating substations of the German company enercity (https://zenodo.org/records/19496480), winter by winter, each compared with the others. The data come with a list of the faults that customers reported. The program did not receive it, and the days were written down before they were compared with it. There were 50 winters of single substations in which a customer reported a fault. In 21 of them the report came between one day before and seven days after the named day. When the list is moved by other numbers of days, it is about three on average and never more than seven; with the lists of the other substations it is about six. Fourteen of the 21 reports came only after the named day.
- One of these substations day by day: on January 8 the flow was 2,156 litres per hour, on January 9, the named day, it fell to 808. On January 13 the customer reported that there was no heat. A blocked pump was replaced. (The authors have shifted the dates of this record by a number of years that they do not disclose.)
- Another substation, in another winter: from January 8, the named day, there was no heat for three days, and the list has no entry about it. A year later the same happened on January 7, and the program named that day as well.
- 21 wind turbines of a farm in Scotland (https://zenodo.org/records/20204946). On 13 of them the turbine stood still for at least an hour in total on the named day; by chance it would be about two.
- Ten wind turbines of a farm in Greece. They come with a log of their own controllers (the sheets WT01_logs to WT10_logs in the same file). The program did not receive it, and I compared the two only after the days had been written down. On nine of the ten turbines the log holds an alarm on the named day. When the log is moved by 1 to 150 days, it is about one on average and never more than five.
- Behind four of those nine days there was a technical fault, for example a failed pressure tank in the control of a blade, and on the others a strong wind had stopped the turbine for a time. On the tenth turbine I do not know what happened.
- MetroPT, February 11, 2022. In the evening the compressor began to work without a break, and it did not stop for about six hours. The train operator's list of failures does not mention it.
- MetroPT-3, May 13, 2020. The compressor worked without a break for about eleven hours. The list does not mention this day either.
- MetroPT2, June 4, 2022. The readings of that day had been copied into the file from another compressor.
- The pump sensor data on Kaggle, May 7, 2018. The program reported a change on 16 signals at once. In the raw readings, a group of about twenty sensors stayed at less than a third of its usual level from May 7 to May 15, and the status column says normal work all that time.

For comparison: a simple textbook rule on daily averages named such a day on eight of the ten Greek turbines, on 18 of the 21 Scottish ones, and in eight or twelve of the 50 winters of the heating substations, depending on how the rule is written, where the program did it in 21. With two healthy weeks instead of four it was nine of 57 for the rule and 17 for the program, and with the healthy weeks taken a month later 13 of 39 for the rule and 15 for the program. The windiest day of each Greek turbine had an alarm in the log on all ten.

## One page every morning

The version for daily work reads new files as they come and writes one page a day: which machine has moved away from its normal range, which sensors show it, what each of them showed and what it should have shown. Nothing is set for a machine; the owner names only the healthy weeks. The same program, without changing a single number, went through the compressors, the pump, the wind turbines and the heating substations, and it wrote on average about once in two and a half months about each of them.

What was behind its messages:

- Heating substations, 97 winters. They came from two manufacturers. At one of them the program wrote between one and seven days before 13 of the 35 faults that customers reported; by chance it would have been about five. At the other it wrote mostly on the day of the report itself.
- Wind turbines. In Scotland almost nine in ten of the messages came on a day when the turbine stood still for at least an hour, and in Greece about seven in ten on a day when the turbine's own controller gave an alarm; by chance it would have been about one in ten and one in seven. There the program shows what has happened, and it gives no warning before it.
- The three compressors, about nine months of watching taken together: one message, on the day on which a pipe ruptured (MetroPT, February 28, 2022).
- The water pump: about once in two to three weeks. I know too few of its failures to say how often these messages are right.

The program received the readings one day after another, so it never knew what came next.

## Where its work ends

- The program shows that a machine has changed, and since when. It does not foretell a failure.
- It does not warn of a fault that comes suddenly, and it does not point to the part that has to be replaced.
- On bearings, batteries and oil wells, simple measures did as well as the formula or better.
- The program has not yet worked at any plant. For daily work I tested it by giving it archived readings one day after another.

## If you use these data

- MetroPT2, June 4, 2022, from 08:19 to 16:22: these are the readings of MetroPT from February 28, 2022, 19:42, to March 1, 2022, 07:49.
- MetroPT2, from July 11, 2022, 08:10 to July 14, 2022, 12:22: these are the readings of MetroPT from May 30 to June 2, 2022.
- MetroPT-3, from February 1 to February 28, 2020: these are the readings of the MetroPT2 compressor from July 2022. In that copy, July 11 to July 14 are its real readings. The oil points to the true date: its six warmest days are the six hottest days in Porto between July 1 and July 28, 2022 (July 7 to 9 and July 12 to 14; weather: https://open-meteo.com/).
- MetroPT, February 11 to 12, 2022: the compressor runs without a break for about six hours. The list of failures does not mention it.
- MetroPT-3, May 13 to 14, 2020: the compressor runs without a break for about eleven hours. The list does not mention it. Another project describes the same run: https://github.com/bkuriakose-labs/industrial-ai-platform
- The file of MetroPT-3 repeats the same readings for hours in several places, 170 hours in total. That project and https://github.com/marcospaula/MetroPT_Reliability_Agent describe them.
- The wind farm in Greece (https://zenodo.org/records/14546480): the data of turbine WT01 on March 27, 2020, and of turbine WT02 from May 5 to May 6, 2020, hold zeros in the temperatures, the speeds and the wind. The log sheets of the same file show what was going on: a failed pressure tank in the control of a blade on WT01 (pitch accumulator), and WT02 stopped twice by alarms on May 5. In the same rows the power column holds about 2,100 kW on average for WT02, although the log has the turbine in an emergency stop until the evening of May 6, so that column adds up to about 37 MWh that WT02 did not produce, and to about 5.5 MWh on WT01. The energy counters of both turbines show no production in the same rows.
- PreDist (https://zenodo.org/records/19496480), substation 5 of manufacturer 2: no heat from January 8 to 10, and in the next winter from January 7 to 9. The list of disturbances has no entry for these days.
- Pump sensor data (https://www.kaggle.com/datasets/nphantawee/pump-sensor-data), May 1 to May 4 and May 7 to May 15, 2018: a large part of the sensors is at less than a third of its usual level, and the status column says normal work.

A quick check of MetroPT2 needs only that file. The time and the GPS columns were not copied, only the sensor readings. So on June 4 the file (https://zenodo.org/records/7766691) shows the train moving, for more than half an hour in total, with almost no air pressure (TP3 below 1 bar). On all the other days, outside the two copied stretches, the pressure never fell below 7 bar while the train was moving.

Four researchers describe the same copies in a preprint of December 9, 2026. I found it after my own comparison: https://www.preprints.org/manuscript/202612.0957 They take February 2020 as the original and July 2022 as the copy; the weather points the other way.

## The healthy weeks, and what I do not have yet

In the public records nobody explains which weeks were healthy, and why. So in all of them I took weeks near a beginning: of the record, of the heating season, or of the time after a repair. I do not have a single result yet in which somebody who knows the machine pointed to its healthy weeks and explained them.

## Choose a record and check me

Choose any record, a public one or one of your own machines, and tell me only which weeks were healthy. You do not tell me what happened to the machine later. I give you back one day to start with, a list of the other days and, for each sensor that changed, what it usually showed and how far it went. You compare them with your own log. What to prepare: https://eurecaintelligent.dev/machine-owners

Write to me at lukashtrzeciak@gmail.com.

## What is ready to be taken over

- The formula, with patent applications filed with the United States Patent and Trademark Office.
- The program: it takes the files a company already has, in Excel, CSV or ZIP, and writes one page for every day, in English, German and Polish.
- Two reports, each with a finished example: about a single machine (https://eurecaintelligent.dev/sample-report.pdf) and about many heating substations (https://eurecaintelligent.dev/sample-report-heating.pdf).
- All the measurements on public data, the weak ones too, so that each can be repeated.

## About this repository

There is no code here, and I do not send the program to anyone: one copy would be enough, and all my work would be out for free. The program can work on a closed server, where the readings come in and the results go out, until somebody decides to take it over. Today one thing is possible: a test on the readings of your machines. I do not describe how the formula is built, because the method is the subject of patent applications filed with the United States Patent and Trademark Office.

All rights to the formula and the program belong to me alone; there is no company and there are no partners.

Lukasz Trzeciak, https://eurecaintelligent.dev, https://www.linkedin.com/in/lukasz-trzeciak-eureca/
