# Tasks  
Work through the checklist of deciding on how to address the quality attribute of Availability in your system. (See Week 7's lecture/reading content.) Select appropriate architectural tactics to ensure availability based on your decisions. Your architecture should use at least three architectural availability tactics. 

Create section "Architecture Tactics - Availability" where you 
1. include your check list 
2. the architecture tactic you selected 
3. how this tactic is manifested in your design 
4. how you plan to test whether your quality attribute objective will be met. 

# Checklist
1. Allocation of responsibility
- Which units need to be highly available?
- Who is responsible for detection, prevention, and repairs of failures?
2. Coordination model
- Who coordinates work under faulty conditions?
- Who coordinates repairs and reintroduction?
3. Data model
- Which data needs to be highly available?
- What failures may arise from data being unavailable or incorrect?
- Can faulty data be ignored? Cached? Recovered?
4. Management of resources
- What resources are needed for all services to meet availability attributes?
- Can we predict unavailability based on resource consumption?
5. Mapping among architectural elements
- Which artifacts may produce faulty behaviour?
- How can artifacts be reconfigured in the presence of faults?
- How quickly can artifacts be reconfigured?
6. Binding time decisions
 - Is the availability plan working for all variations to choose from?
7. Choice of technology