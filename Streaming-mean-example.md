# Requirements

* Gnu parallel

# Preliminaries

Following is bash.

## Set some global parameters

This determines the number of simulated data points, number of bootstrap iterations, number of jobs and block size.

```bash
n_data=100000
n_boot=200
ss_rate=1
njobs=6
blocksize=$(awk -v n_data=$n_data -v njobs=$njobs 'BEGIN { print 107/10000*n_data/njobs"k" }')
```

## Create some reusable functions

This function computes the online mean and standard deviation.

```bash
function mean_stddev() {
    n_samples=$1
    ss_rate=$2
    awk -v n_samples=$n_samples -v ss_rate=$ss_rate '
    {
        s0 += $2
        s1 += $2*$1
        s2 += $2*$1**2
    }
    END {
        if (n_samples == 0) { n_samples = 1 }
        print s1/s0,sqrt((s0 * s2 - s1 * s1)/(s0 * (s0 - 1)))/sqrt(n_samples/ss_rate)
    }' ;
}
export -f mean_stddev
```

This is the inner bootstrap command.

```bash
function inneronlinecmd () {
    sdbootstrap_inner.py --online_update WeightedMeanUpdater ;
}
export -f inneronlinecmd
```

This is the outer bootstrap command.

```bash
function innerbatchcmd () {
    sdbootstrap_inner.py --batch_update WeightedMeanUpdater ;
}
export -f innerbatchcmd
```

# Simulate data

This generates `n_data` data points by drawing uniform random numbers between 0 and 1. The expectation is 0.5 and the variance is 1/12 = 0.08333...

```bash
if [ ! -f data.txt ]; then
    awk -v n_data=$n_data '
    BEGIN {
        for (i=1;i<=n_data;i++) {
            print rand(),1
        }
    }' > data.txt
fi
```

# Serial batch (standard bootstrap)

Expected mean is 0.5, and expected standard error on the mean is sqrt(1/12)/sqrt(n_data) = 0.000913.

```bash
time cat data.txt | innerbatchcmd > pyboot_out0.txt
cat data.txt | mean_stddev $n_data 1
cut -d' ' -f 3,4 pyboot_out0.txt | mean_stddev 0 $ss_rate
```

# Serial chained batch

```bash
time parallel --pipepart --jobs 1 --block $blocksize -a data.txt innerbatchcmd | \
 sdbootstrap_outer.py > pyboot_out1.txt
cat data.txt | mean_stddev $n_data 1
cut -d' ' -f 3,4 pyboot_out1.txt | mean_stddev 0 $ss_rate
```

# Parallel batch

```bash
time parallel --pipepart --jobs $njobs --block $blocksize -a data.txt innerbatchcmd | \
 sdbootstrap_outer.py > pyboot_out2.txt
cat data.txt | mean_stddev $n_data 1
cut -d' ' -f 3,4 pyboot_out2.txt | mean_stddev 0 $ss_rate
```

# serial online

```bash
time parallel --pipepart --jobs 1 --block 10M -a data.txt inneronlinecmd \
 > pyboot_out3.txt
cat data.txt | mean_stddev $n_data 1
cut -d' ' -f 3,4 pyboot_out3.txt | mean_stddev 0 $ss_rate
```

# serial chained online

```bash
time parallel --pipepart --jobs 1 --block $blocksize -a data.txt inneronlinecmd | \
 sdbootstrap_outer.py > pyboot_out4.txt
cat data.txt | mean_stddev $n_data 1
cut -d' ' -f 3,4 pyboot_out4.txt | mean_stddev 0 $ss_rate
```

# Parallel online

```bash
time parallel --pipepart --jobs $njobs --block $blocksize -a data.txt inneronlinecmd | \
 oblb_outer.py > pyboot_out5.txt
cat data.txt | mean_stddev $n_data 1
cut -d' ' -f 3,4 pyboot_out5.txt | mean_stddev 0 $ss_rate
```