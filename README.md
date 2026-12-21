# Early warning of machine faults from sensor readings

I am building a program that establishes, from sensor readings alone, whether a machine still works the way it did when it was healthy. On a metro train compressor in Porto, the program raised an alarm seven and a half days before an air leak. When the healthy period was somewhat shorter or longer, alarms on three other sensors came more than five days before it.

**Full article and results: https://eurecaintelligent.dev/article**

## Results on public data

- The train operator required failures to be detected at least two hours before the moment the train is no longer fit to run. On that compressor, of the 27 alarms from three months, 24 came within the two weeks before a failure, during a failure, or within a day after it.
- On batteries, the program warned before the end of life of 116 of 128 cells.
- On oil wells, the formula raised 56 percent fewer false alarms than a widely known detection method, and detected about 1 percent fewer real events.

## Limits

- The program does not warn of a fault that comes suddenly, and it does not point to the part that has to be replaced.
- On the second compressor it recorded no alarm before two of the three failures.
- On the second and third compressors, alarms came before failures only somewhat more often than at other times.
- The program has not yet worked at any plant.

## About this repository

There is no code here. I do not describe how the formula is built, because the method is the subject of patent applications filed with the United States Patent and Trademark Office.

All rights to the formula and the program belong to me alone; there is no company and there are no partners.

## Contact

If you are responsible for machines that record sensor readings, and you can describe when they work healthy and what their healthy limits are, write to me at lukashtrzeciak@gmail.com.

Lukasz Trzeciak, https://eurecaintelligent.dev, https://www.linkedin.com/in/lukasz-trzeciak-eureca/
