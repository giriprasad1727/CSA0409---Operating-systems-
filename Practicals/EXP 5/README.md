#!/bin/bash
echo "Interrupt Information"
cat /proc/interrupts

echo "Context Switches"
vmstat 1 5
