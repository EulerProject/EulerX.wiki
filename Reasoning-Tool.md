## General commands
To see all EulerX commands, please use
* `euler -h`

The basic command is
* `euler -i INPUT.TXT -e ENCODINGS [--reasoner=REASONER] [OTHER_OPTIONS]`

## Consistent example: [abstract4](https://github.com/EulerProject/EulerX/tree/main/example/abstract4/abstract4.txt)
* Input visualization 
`euler -i abstract4.txt --iv`

* Get all possible worlds (individual pw view and summary view) and polynomial encoding:
 * Using DLV: `euler -i abstract4.txt -e mnpw`
 * Using Potassco: `euler -i abstract4.txt -e mnpw --reasoner=gringo`
* Support combined concept: `euler -i abstract4.txt -e mncb`

## Inconsistent example: [coverage](https://github.com/EulerProject/EulerX/blob/main/example/coverage/coverage.txt)
* Black-box inconsistency repair
 * `euler -i coverage.txt -e mnpw --repair=topdown`
 * `euler -i coverage.txt -e mnpw --repair=HST`, this will give you MIS

* Mixed black-box/white-box inconsistency repair, this will give you MIS
 * `euler -i coverage.txt -e mnpw --ie`

## Use-cases of examples
### Input visualizations (Examples [abstract4](https://github.com/EulerProject/EulerX/blob/main/example/abstract4/abstract4.txt)):   
The input txt file:
```
taxonomy 1 Taxonomy1
(A B C D E)

taxonomy 2 Taxonomy2
(A B D F G)

articulation abs abstract
[1.A {is_included_in equals} 2.A]
[1.B equals 2.B]
[1.C {is_included_in overlaps} 2.F]
[1.D equals 2.D]
[1.E {equals overlaps} 2.G]
```

The input visualization:   
![](https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4.png)

The command line:
* `euler -i abstract4.txt --iv`

### Inconsistency analysis (Example [coverage](https://github.com/EulerProject/EulerX/blob/main/example/coverage/coverage.txt))   
![](https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/coverage.png)

The command line
* `lattice.sh coverage.txt`

The lattice visualization   
![](https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/coverage_fulllat.png)

### The consistent example (Example [abstract4](https://github.com/EulerProject/EulerX/blob/main/example/abstract4/abstract4.txt))
Individual / summary-view possible worlds visualization
The command line:
* `euler -i abstract4.txt -e mnpw`   
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png
https://github.com/EulerProject/EulerX/blob/main/example/images_in_wiki/abstract4_0_mnpw.png


The visualization of summary-view of “all worlds”

Possible worlds cluster
The command line:
* `euler -i abstract4.txt -e mnpw --pwcluster --simpcluster`
