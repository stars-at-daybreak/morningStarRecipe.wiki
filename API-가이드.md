# Supabase API 가이드 (TypeScript)

## 기본 설정

### 1. 설치
```bash
npm install @supabase/supabase-js
```

### 2. 타입 생성
```bash
supabase gen types typescript --project-id your-project-id > src/types/database.types.ts
```

### 3. 클라이언트 설정
```typescript
// src/lib/supabase.ts
import { createClient } from '@supabase/supabase-js'
import { Database } from '../types/database.types'

const supabaseUrl = process.env.REACT_APP_SUPABASE_URL!
const supabaseKey = process.env.REACT_APP_SUPABASE_ANON_KEY!

export const supabase = createClient<Database>(supabaseUrl, supabaseKey)

// 편리한 타입 정의
export type Tables<T extends keyof Database['public']['Tables']> = 
  Database['public']['Tables'][T]['Row']
```

### 4. 기본 타입
```typescript
// src/types/index.ts
import { Tables } from '../lib/supabase'

export type Recipe = Tables<'recipes'>
export type User = Tables<'users'>

export interface ApiResponse<T> {
  data: T | null
  error: string | null
}
```

## 인증

```typescript
// src/services/auth.ts
import { supabase } from '../lib/supabase'
import type { User } from '@supabase/supabase-js'
import type { ApiResponse } from '../types'

export const signUp = async (email: string, password: string): Promise<ApiResponse<User>> => {
  const { data, error } = await supabase.auth.signUp({ email, password })
  return { data: data.user, error: error?.message || null }
}

export const signIn = async (email: string, password: string): Promise<ApiResponse<User>> => {
  const { data, error } = await supabase.auth.signInWithPassword({ email, password })
  return { data: data.user, error: error?.message || null }
}

export const signOut = async (): Promise<ApiResponse<null>> => {
  const { error } = await supabase.auth.signOut()
  return { data: null, error: error?.message || null }
}
```

### 인증 훅
```typescript
// src/hooks/useAuth.ts
import { useState, useEffect } from 'react'
import { supabase } from '../lib/supabase'
import type { User } from '@supabase/supabase-js'

export const useAuth = () => {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    supabase.auth.getSession().then(({ data: { session } }) => {
      setUser(session?.user ?? null)
      setLoading(false)
    })

    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (event, session) => {
        setUser(session?.user ?? null)
        setLoading(false)
      }
    )

    return () => subscription.unsubscribe()
  }, [])

  return { user, loading }
}
```

## 데이터베이스 연동

```typescript
// src/services/recipes.ts
import { supabase } from '../lib/supabase'
import type { Recipe, ApiResponse } from '../types'

export const getRecipes = async (): Promise<ApiResponse<Recipe[]>> => {
  const { data, error } = await supabase
    .from('recipes')
    .select('*')
    .order('created_at', { ascending: false })
  
  return { data, error: error?.message || null }
}

export const getRecipe = async (id: string): Promise<ApiResponse<Recipe>> => {
  const { data, error } = await supabase
    .from('recipes')
    .select('*')
    .eq('id', id)
    .single()
  
  return { data, error: error?.message || null }
}

export const createRecipe = async (recipe: Omit<Recipe, 'id' | 'created_at'>): Promise<ApiResponse<Recipe>> => {
  const { data, error } = await supabase
    .from('recipes')
    .insert([recipe])
    .select()
    .single()
  
  return { data, error: error?.message || null }
}

export const updateRecipe = async (id: string, updates: Partial<Recipe>): Promise<ApiResponse<Recipe>> => {
  const { data, error } = await supabase
    .from('recipes')
    .update(updates)
    .eq('id', id)
    .select()
    .single()
  
  return { data, error: error?.message || null }
}

export const deleteRecipe = async (id: string): Promise<ApiResponse<null>> => {
  const { error } = await supabase
    .from('recipes')
    .delete()
    .eq('id', id)
  
  return { data: null, error: error?.message || null }
}
```

## React 컴포넌트

### 레시피 목록
```tsx
// src/components/RecipeList.tsx
import React, { useState, useEffect } from 'react'
import { getRecipes } from '../services/recipes'
import type { Recipe } from '../types'

const RecipeList: React.FC = () => {
  const [recipes, setRecipes] = useState<Recipe[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    const fetchRecipes = async () => {
      const { data, error } = await getRecipes()
      if (data) setRecipes(data)
      setLoading(false)
    }

    fetchRecipes()
  }, [])

  if (loading) return <div>로딩 중...</div>

  return (
    <div>
      {recipes.map((recipe) => (
        <div key={recipe.id}>
          <h3>{recipe.title}</h3>
          <p>{recipe.description}</p>
        </div>
      ))}
    </div>
  )
}

export default RecipeList
```

### 레시피 생성
```tsx
// src/components/CreateRecipe.tsx
import React, { useState } from 'react'
import { createRecipe } from '../services/recipes'
import { useAuth } from '../hooks/useAuth'

interface FormData {
  title: string
  description: string
}

const CreateRecipe: React.FC = () => {
  const { user } = useAuth()
  const [formData, setFormData] = useState<FormData>({
    title: '',
    description: ''
  })
  const [loading, setLoading] = useState(false)

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    if (!user) return
    
    setLoading(true)
    const { data, error } = await createRecipe({
      ...formData,
      user_id: user.id
    })

    if (error) {
      alert('오류: ' + error)
    } else {
      alert('레시피 생성 완료!')
      setFormData({ title: '', description: '' })
    }
    setLoading(false)
  }

  const handleChange = (e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>) => {
    const { name, value } = e.target
    setFormData(prev => ({ ...prev, [name]: value }))
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="title"
        placeholder="제목"
        value={formData.title}
        onChange={handleChange}
        required
      />
      <textarea
        name="description"
        placeholder="설명"
        value={formData.description}
        onChange={handleChange}
        required
      />
      <button type="submit" disabled={loading}>
        {loading ? '저장 중...' : '레시피 생성'}
      </button>
    </form>
  )
}

export default CreateRecipe
```

## React Query 사용

```typescript
// src/hooks/useRecipes.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { getRecipes, createRecipe, updateRecipe, deleteRecipe } from '../services/recipes'
import type { Recipe } from '../types'

export const useRecipes = () => {
  return useQuery({
    queryKey: ['recipes'],
    queryFn: async () => {
      const { data, error } = await getRecipes()
      if (error) throw new Error(error)
      return data
    }
  })
}

export const useCreateRecipe = () => {
  const queryClient = useQueryClient()
  
  return useMutation({
    mutationFn: (recipe: Omit<Recipe, 'id' | 'created_at'>) => createRecipe(recipe),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['recipes'] })
    }
  })
}
```

## 파일 업로드

```typescript
// src/services/storage.ts
import { supabase } from '../lib/supabase'
import type { ApiResponse } from '../types'

interface UploadResult {
  url: string
  path: string
}

export const uploadImage = async (file: File, fileName: string): Promise<ApiResponse<UploadResult>> => {
  const { data, error } = await supabase.storage
    .from('images')
    .upload(fileName, file)

  if (error) return { data: null, error: error.message }

  const { data: { publicUrl } } = supabase.storage
    .from('images')
    .getPublicUrl(data.path)

  return { 
    data: { url: publicUrl, path: data.path }, 
    error: null 
  }
}
```

## 실시간 기능

```typescript
// src/hooks/useRealtimeRecipes.ts
import { useEffect, useState } from 'react'
import { supabase } from '../lib/supabase'
import type { Recipe } from '../types'

export const useRealtimeRecipes = () => {
  const [recipes, setRecipes] = useState<Recipe[]>([])

  useEffect(() => {
    const subscription = supabase
      .channel('recipes')
      .on('postgres_changes', 
        { event: 'INSERT', schema: 'public', table: 'recipes' },
        (payload) => {
          setRecipes(prev => [payload.new as Recipe, ...prev])
        }
      )
      .subscribe()

    return () => subscription.unsubscribe()
  }, [])

  return recipes
}
```

## 주요 팁

- **타입 안전성**: Database 타입 사용으로 컴파일 타임 에러 방지
- **제네릭**: `supabase<Database>` 로 타입 추론 향상  
- **인터페이스**: API 응답과 폼 데이터용 인터페이스 분리
- **에러 처리**: `error?.message` 로 안전한 에러 접근
- **React Query**: 캐싱과 상태 관리 개선

---
**참고**: [[Supabase TypeScript 가이드](https://supabase.com/docs/guides/api/generating-types)](https://supabase.com/docs/guides/api/generating-types)