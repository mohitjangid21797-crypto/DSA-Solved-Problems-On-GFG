## 01. BFS of Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1)

### Problem Description

**Task:** Given a connected undirected graph containing V vertices, represented by a 2-d adjacency list adj[][], where each adj[i] represents the list of vertices connected to vertex i.Perform a Breadth First Search (BFS) traversal starting from vertex 0, visiting vertices from left to right according to the given adjacency list, and return a list containing the BFS traversal of the graph.Note: Do traverse in the same order as they are in the given adjacency list.Examples:Input: adj[][] = [[2, 3, 1], [0], [0, 4], [0], [2]]Output: [0, 2, 3, 1, 4]Explanation: Starting from 0, the BFS traversal will follow these steps: Visit 0 → Output: 0 Visit 2 (first neighbor of 0) → Output: 0, 2 Visit 3 (next neighbor of 0) → Output: 0, 2, 3 Visit 1 (next neighbor of 0) → Output: 0, 2, 3, 1Visit 4 (neighbor of 2) → Final Output: 0, 2, 3, 1, 4Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3, 4], [2], [2]]Output: [0, 1, 2, 3, 4]Explanation: Starting from 0, the BFS traversal proceeds as follows: Visit 0 → Output: 0 Visit 1 (the first neighbor of 0) → Output: 0, 1 Visit 2 (the next neighbor of 0) → Output: 0, 1, 2 Visit 3 (the first neighbor of 2 that hasn't been visited yet) → Output: 0, 1, 2, 3 Visit 4 (the next neighbor of 2) → Final Output: 0, 1, 2, 3, 4

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 14:45:29
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> bfs(vector<vector<int>> &adj) {
        // code here
        int v = adj.size();
        vector<int>ans;
            queue<int>q;
            vector<bool>visited(v,0);
            q.push(0);
            visited[0] = 1;
            while (!q.empty())
            {
               int temp = q.front();
               q.pop();
               ans.push_back(temp);
               for (int i = 0; i < adj[temp].size(); i++)
               {
                  if(visited[adj[temp][i]]==0)
                  {
                    q.push(adj[temp][i]);
                    visited[adj[temp][i]] = 1;
                  }
               }

            }

            return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-11-30 20:41:37
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> bfs(vector<vector<int>> &adj) {
        // code here
        int v = adj.size();
        vector<int>ans;
            queue<int>q;
            vector<bool>visited(v,0);
            q.push(0);
            visited[0] = 1;
            while (!q.empty())
            {
               int temp = q.front();
               q.pop();
               ans.push_back(temp);
               for (int i = 0; i < adj[temp].size(); i++)
               {
                  if(visited[adj[temp][i]]==0)
                  {
                    q.push(adj[temp][i]);
                    visited[adj[temp][i]] = 1;
                  }
               }

            }

            return ans;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-11-30 20:35:15
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> bfs(vector<vector<int>> &adj) {
        // code here
        int v = adj.size();
        vector<int>ans;
        vector<bool>visited(v , 0);
        queue<int>q;
        q.push(0);
        visited[0] = 1;
        while(!q.empty())
        {
            int temp = q.front();
            q.pop();
            ans.push_back(temp);
            for(int i = 0 ; i<adj[temp].size() ; i++)
            {
                if(visited[adj[temp][i]]==0)
                {
                  visited[adj[temp][i]] = 1;
                  q.push(adj[temp][i]);
                }
            }
        }
        return ans;
    }
};
```

#### Solution 4 (C++)

- **Submitted:** 2026-11-30 20:34:57
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> bfs(vector<vector<int>> &adj) {
        // code here
        int v = adj.size();
        vector<int>ans;
        vector<bool>visited(v , 0);
        queue<int>q;
        q.push(0);
        visited[0] = 1;
        while(!q.empty())
        {
            int temp = q.front();
            q.pop();
            ans.push_back(temp);
            for(int i = 0 ; i<adj[temp].size() ; i++)
            {
                if(visited[adj[temp][i]]==0)
                {
                  visited[adj[temp][i]] = 1;
                  q.push(adj[temp][i]);
                }
            }
        }
        return ans;
    }
};
```

#### Solution 5 (C++)

- **Submitted:** 2026-11-30 20:31:20
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> bfs(vector<vector<int>> &adj) {
        // code here
        int v = adj.size();
        vector<int>ans;
        vector<bool>visited(v , 0);
        queue<int>q;
        q.push(0);
        visited[0] = 1;
        while(!q.empty())
        {
            int temp = q.front();
            q.pop();
            ans.push_back(temp);
            for(int i = 0 ; i<adj[temp].size() ; i++)
            {
                if(visited[adj[temp][i]]==0)
                {
                  visited[adj[temp][i]] = 1;
                  q.push(adj[temp][i]);
                }
            }
        }
        return ans;
    }
};
```

*Generated on: 12/1/2026, 3:00:10 PM*