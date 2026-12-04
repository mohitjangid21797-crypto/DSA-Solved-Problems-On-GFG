## 01. Topological Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/topological-sort/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], return a topological ordering of its vertices.A topological ordering is a linear ordering of vertices such that for every directed edge u - > v, vertex u appears before vertex v in the ordering.Note: Multiple valid topological orderings may exist. Any valid ordering is accepted. The output is true if the returned ordering is valid; otherwise, it is false.Examples:Input: adj[][] = [[], [0], [0], [0]]Output: trueExplanation: The output true denotes that the order is valid. Few valid Topological orders for the given graph are:
[3, 2, 1, 0][1, 2, 3, 0][2, 3, 1, 0]Input: adj[][] = [[], [3], [3], [], [1, 0], [0, 2]]Output: true

#### Examples

##### Example 1

- **Explanation:** The output true denotes that the order is valid. Few valid Topological orders for the graph are:[4, 5, 0, 1, 2, 3][5, 2, 4, 0, 1, 3]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-04 09:04:58
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> topoSort(vector<vector<int>>& Adj) {
        // code here
        int vertex = Adj.size();
        vector<int>indegree(vertex , 0);
            for (int i = 0; i < vertex; i++)
            {
                for (int j = 0; j<Adj[i].size(); j++)
               {
                   indegree[Adj[i][j]]++;
               }

            }


            vector<int>ans;
            queue<int>q;
            for (int i = 0; i < vertex; i++)
            {
               if(indegree[i]==0)
               q.push(i);
            }

            while (!q.empty())
            {
                int temp  = q.front();
                q.pop();
                ans.push_back(temp);
                indegree[temp]--;
                for(int i = 0 ; i<Adj[temp].size() ; i++)
                {
                    indegree[Adj[temp][i]]--;
                    if(indegree[Adj[temp][i]]==0)
                    q.push(Adj[temp][i]);
                }
            }
             return ans;
    }
    
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-04 09:04:39
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> topoSort(vector<vector<int>>& Adj) {
        // code here
        int vertex = Adj.size();
        vector<int>indegree(vertex , 0);
            for (int i = 0; i < vertex; i++)
            {
                for (int j = 0; j<Adj[i].size(); j++)
               {
                   indegree[Adj[i][j]]++;
               }

            }


            vector<int>ans;
            queue<int>q;
            for (int i = 0; i < vertex; i++)
            {
               if(indegree[i]==0)
               q.push(i);
            }

            while (!q.empty())
            {
                int temp  = q.front();
                q.pop();
                ans.push_back(temp);
                indegree[temp]--;
                for(int i = 0 ; i<Adj[temp].size() ; i++)
                {
                    indegree[Adj[temp][i]]--;
                    if(indegree[Adj[temp][i]]==0)
                    q.push(Adj[temp][i]);
                }
            }
             return ans;
    }
    
};
```

*Generated on: 12/4/2026, 9:19:24 AM*