#!/bin/bash
echo "Process Information"
ps -ef

echo "Current Process Details"
cat /proc/$$/status

echo "Running Processes"
top -b -n 1
