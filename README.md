import random 
import numpy as np 
import matplotlib.pyplot as plt 

# ----------------------------- 
# Parameters 
# ----------------------------- 
DNA_ALPHABET = ['A', 'T', 'C', 'G'] 
MOTIF = "TATAAA" 
SEQ_LENGTH = 100 
N_SEQUENCES = 1000 

# ----------------------------- 
# Functions 
# ----------------------------- 
def generate_random_dna(length): 
    """Generate a random DNA sequence"""
    return ''.join(random.choices(DNA_ALPHABET, k=length))  # Fixed quotes

def insert_motif(sequence, motif): 
    """Insert motif at a random position""" 
    pos = random.randint(0, len(sequence) - len(motif)) 
    return sequence[:pos] + motif + sequence[pos+len(motif):] 

def count_motif(sequences, motif): 
    """Count how many sequences contain the motif""" 
    return sum(motif in seq for seq in sequences) 

# ----------------------------- 
# Simulate datasets 
# ----------------------------- 
# Dataset 1: Random DNA 
random_sequences = [generate_random_dna(SEQ_LENGTH) for _ in range(N_SEQUENCES)] 

# Dataset 2: Regulatory-like DNA (motif injected) 
regulatory_sequences = [] 
for _ in range(N_SEQUENCES): 
    seq = generate_random_dna(SEQ_LENGTH) 
    seq = insert_motif(seq, MOTIF) 
    regulatory_sequences.append(seq) 

# ----------------------------- 
# Motif counting 
# ----------------------------- 
random_count = count_motif(random_sequences, MOTIF) 
regulatory_count = count_motif(regulatory_sequences, MOTIF) 

print(f"Motif found in Random DNA: {random_count}/{N_SEQUENCES}") 
print(f"Motif found in Regulatory DNA: {regulatory_count}/{N_SEQUENCES}") 

# ----------------------------- 
# Visualization 
# ----------------------------- 
labels = ['Random DNA', 'Regulatory DNA'] 
values = [random_count, regulatory_count] 

plt.figure(figsize=(6,4)) 
plt.bar(labels, values, color=['gray', 'darkred']) 
plt.ylabel('Number of sequences containing motif') 
plt.title('Motif Enrichment Simulation (TATA Box)') 
plt.grid(axis='y', linestyle='--', alpha=0.6) 
plt.tight_layout() 
plt.show()
